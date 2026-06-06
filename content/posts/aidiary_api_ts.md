---
title: aidiary-api.ts
published: 2026-06-03
description: 'api.ts'
image: '/assets/desktop-banner/14.jpeg'
tags: [自主学习]
category: '知识点'
draft: false 
lang: 'zh-CN'
---

# Axios API请求封装 + Token无感刷新拦截器 整体&分段详解
## 一、整体介绍
这份代码是**Vue3 + Vite 项目通用Axios请求封装方案**，核心目标：统一接口请求配置、后端返回数据扁平化处理、**401过期自动刷新RefreshToken实现无感续期**、Token全部存放HttpOnly Cookie不靠前端存localStorage。
整体分为5大块：
1. Axios实例初始化：统一baseURL、超时、跨域Cookie、请求头全局配置；
2. 全局状态变量：控制刷新锁`isRefreshing`、失败请求队列`failedQueue`、防止重复跳转登录标记`hasRedirectedForAuth`；
3. 工具函数：队列处理`processQueue`、登录失效统一清理+页面跳转`handleAuthExpired`；
4. 响应成功拦截：后端统一返回格式解构，自动剥壳`{code,message,request_id,data}`，业务直接拿data；
5. 响应错误拦截：核心**Token自动刷新逻辑**，401时排队等待刷新Token，刷新成功批量重试排队接口、刷新失败清空队列并强制登出跳转登录页。

关键设计亮点：
- 使用`withCredentials: true`靠后端HttpOnly Cookie存储access/refresh，前端不操作令牌，安全防XSS；
- 刷新锁+请求队列：同一时间段大量接口同时401，**只发起一次刷新请求**，其余请求入队等待，避免并发重复刷新；
- 防重复跳转：多个接口同时过期只跳转一次登录页。

> 环境依赖：vite环境变量`VITE_API_BASE_URL`、Zustand/Pinia的authStore全局登录状态。

## 二、局部逐段拆解
### 1. 头部导入与环境变量 + Axios实例创建
```ts
import axios from 'axios'
import { useAuthStore } from '@/store/authStore'
const API_BASE_URL = import.meta.env.VITE_API_BASE_URL || ''

export const api = axios.create({
  baseURL: API_BASE_URL,
  timeout: 180000,
  withCredentials: true,
  headers: {'Content-Type': 'application/json'},
})
```
- `import.meta.env.VITE_API_BASE_URL`：Vite环境变量，区分开发/生产接口域名，无变量则空；
- `timeout:180000`：3分钟超时，适合大文件上传/大数据查询接口；
- `withCredentials:true`：跨域请求自动携带后端种下的HttpOnly Cookie（RefreshToken/AccessToken存在Cookie），**整个方案不用前端存token**；
- 默认请求头json格式，适配后端JSON接收。

### 2. 全局控制标记变量（刷新核心状态）
```ts
let isRefreshing = false
let failedQueue: Array<{ resolve: (v: any) => void; reject: (e: any) => void }> = []
let hasRedirectedForAuth = false
```
1. `isRefreshing`：布尔锁，`true=正在刷新token`，拦截后续401请求重复调用刷新接口；
2. `failedQueue`：失败请求队列，存储401被拦截、等待token刷新完成后重试的Promise回调；
3. `hasRedirectedForAuth`：防止多个接口同时401时，页面反复多次跳登录页，全局只跳转一次。

### 3. 工具函数1：processQueue 批量处理排队请求
```ts
function processQueue(error: any) {
  failedQueue.forEach((p) => (error ? p.reject(error) : p.resolve(undefined)))
  failedQueue = []
}
```
- **刷新成功(error=null)**：队列里所有pending请求resolve，后续自动重试原始接口；
- **刷新失败(有错误对象)**：队列全部reject抛出异常，接口走业务catch；
- 执行完清空队列，避免内存堆积。

### 4. 工具函数2：handleAuthExpired 登录失效统一处理
```ts
function handleAuthExpired() {
  if (hasRedirectedForAuth) return
  hasRedirectedForAuth = true
  // 清空全局登录状态
  useAuthStore.setState({user: null,isAuthenticated: false,isLoading: false,error: null})
  // 白名单页面：在这些页面不用跳转登录
  const publicPaths = new Set(['/welcome','/login','/register','/forgot-password','/privacy','/terms','/refund'])
  if (!publicPaths.has(window.location.pathname)) {
    window.location.replace('/welcome')
  }
}
```
- 先判断标记，已经跳转过直接return，避免重复跳转；
- 调用authStore清空全局用户登录信息；
- 配置免跳转白名单：登录、注册、隐私协议等页面401不用强制跳转；
- 非白名单页面强制跳转到`/welcome`登录页。

### 5. 响应成功拦截器：后端返回数据自动剥壳
```ts
(response) => {
  const payload = response?.data
  // 判断后端标准返回结构体 {code,message,request_id,data}
  if (payload && typeof payload === 'object' && 'code' in payload && 'message' in payload && 'request_id' in payload && 'data' in payload) {
    response.data = payload.data        // 业务代码直接拿到真实数据，不用每次.data.data
    (response as any).requestId = payload.request_id
    (response as any).message = payload.message
  }
  return response
}
```
后端统一返回规范示例：
```json
{
  "code":200,
  "message":"请求成功",
  "request_id":"uuid",
  "data":{...业务数据}
}
```
拦截器自动把`response.data`赋值为内层`data`，业务调用：`const res = await api.get('/xxx')`，res直接就是业务数据，简化重复取值。

### 6. 响应错误拦截器：401自动刷新Token核心（重点）
```ts
async (error) => {
  const originalRequest = error.config
  // 只处理401 + 当前请求没有标记为重试过(_retry)
  if (error.response?.status === 401 && !originalRequest._retry) {
    // 场景1：刷新token接口自己报401 → RefreshToken过期失效，直接登出跳转
    if (originalRequest.url?.includes('/auth/refresh')) {
      handleAuthExpired()
      return Promise.reject(error)
    }
    // 场景2：正在刷新中，新的401请求入队等待
    if (isRefreshing) {
      return new Promise((resolve, reject) => {
        failedQueue.push({ resolve, reject })
      }).then(() => api(originalRequest))
    }
    // 场景3：不在刷新，开启刷新流程
    originalRequest._retry = true // 标记该请求已进入重试逻辑，防止死循环
    isRefreshing = true
    try {
      // 调用刷新接口，后端通过Cookie里的Refresh生成新AccessToken写入Cookie
      await api.post('/api/v1/auth/refresh')
      processQueue(null) // 刷新成功，放行队列全部请求
      return api(originalRequest) // 重试当前报错接口
    } catch (refreshError) {
      processQueue(refreshError) // 刷新失败，队列全部报错
      handleAuthExpired()
      return Promise.reject(refreshError)
    } finally {
      isRefreshing = false // 无论成功失败，释放刷新锁
    }
  }
  // 非401错误直接抛出
  return Promise.reject(error)
}
```
#### 三段业务逻辑拆分：
1. **刷新接口自身401**：RefreshToken过期，无法续期，直接登出跳转；
2. **正在刷新中又来了401**：请求入队挂起，不重复发起刷新；
3. **空闲状态触发刷新**：上锁→调用refresh接口（后端依靠HttpOnly Cookie刷新令牌）→成功放行队列并重试、失败清空队列+强制登出→finally释放锁。

### 7. 导出
```ts
export const api = axios.create(...)
export default api
```
项目业务页面直接`import api from '@/utils/request'`使用。

## 三、补充业务配套说明
1. **后端配合规则**
   - AccessToken、RefreshToken全部通过Set-Cookie返回，HttpOnly，前端无法读写；
   - `/api/v1/auth/refresh`接口：携带Cookie的Refresh生成新Access写入Cookie；Refresh过期返回401；
2. **边界问题处理**
   - 并发多个接口同时过期：只1次刷新，其余排队，无感刷新；
   - 手动清除Cookie后触发401：刷新失败→自动清登录态跳登录。

