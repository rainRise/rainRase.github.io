---
title: aidiary-authStore.ts
published: 2026-06-04
description: 'authStore.ts'
image: '/assets/desktop-banner/15.jpeg'
tags: [自主学习]
category: '知识点'
draft: false 
lang: 'zh-CN'
---


# 整体+分段逐层讲解
## 一、整体总览
这是**Zustand全局登录状态仓库**：
1. `interface AuthState`：TS类型契约，规定仓库**必须有哪些字段、方法**；
2. `create<AuthState>()`：创建仓库，绑定上面的类型；
3. `persist()`：持久化中间件，实现**部分数据存入LocalStorage，页面刷新不丢失**；
4. `(set)=>({...})`：仓库实体，写初始默认值 + 所有业务方法；
5. persist第二个配置对象：`name`=本地存储key，`partialize`=筛选要持久化的字段。

> 核心四要素总结：
> - `AuthState`：**规定长什么样（类型）**
> - `(set)=>{}`：**实际长成什么样（实现）**
> - `set`：**修改仓库数据唯一工具（改内存）**
> - `partialize(state)`：**挑选哪些字段存浏览器本地（落盘）**

## 二、局部拆分讲解
### 1. 顶部导入
```ts
import { create } from 'zustand'
import { persist } from 'zustand/middleware'
import type { User } from '@/types/auth'
import { authService } from '@/services/auth.service'
```
- `create`：Zustand创建仓库核心函数
- `persist`：持久化中间件（实现localStorage缓存）
- `User`：用户对象TS类型
- `authService`：接口请求工具（登录/注册/获取用户信息）

### 2. interface AuthState【类型定义：约定仓库结构】
```ts
interface AuthState {
  user: User | null
  isAuthenticated: boolean
  isLoading: boolean
  error: string | null

  login: (...)=>Promise<void>
  loginWithPassword: (...)=>Promise<void>
  register: (...)=>Promise<void>
  logout: ()=>Promise<void>
  checkAuth: ()=>Promise<void>
  clearError: () => void
}
```
1. **4个状态变量（数据）**：`user、isAuthenticated、isLoading、error`
2. **6个方法（函数）**：登录、密码登录、注册、登出、校验登录、清空报错
3. **作用**：TS强制约束下方仓库实现必须补齐上面所有属性，少写/写错就红线报错。

### 3. create<AuthState>()(persist(仓库本体, 持久化配置))
语法：Zustand柯里化写法，套上persist中间件。

#### ① 第一大块：persist第一个参数 `(set) => ({ ... })`【仓库本体】

- `set`：**Zustand底层自动注入的修改状态函数（形参）**，不用自己定义，直接调用改仓库数据；
- 大括号内部 = **完整仓库所有内容：初始值 + 全部actions**，对应上面`AuthState`每一项；

##### 1）初始默认字段
```ts
user: null,
isAuthenticated: false,
isLoading: false,
error: null,
```
页面首次加载，仓库内存默认值。

##### 2）所有业务方法（6个，全部用set改状态）
举login举例：
```ts
login: async (email,code)=>{
  set({ isLoading: true, error: null }) // set修改内存状态：开启加载、清空报错
  // 请求接口
  set({user:res.user,isAuthenticated:true,isLoading:false}) // 登录成功更新用户信息
}
```
- 只要执行`set({xx:xx})` → **内存仓库数据立刻更新**；
- persist中间件监听set变化，交给partialize筛选缓存。

> 登出logout：
```ts
finally { set({user:null,isAuthenticated:false}) }
```
set修改这两个字段 → partialize命中 → localStorage同步清空。

#### ② 第二大块：persist第二个配置对象【持久化规则】
```ts
{
  name: 'auth-storage',
  partialize: (state) => ({
    user: state.user,
    isAuthenticated: state.isAuthenticated,
  }),
}
```

1. `name:'auth-storage'`：LocalStorage存储的键名；
2. `partialize:(state)=>{}`
   - `state`：**Zustand自动传入的整份仓库数据**（就是上面`(set)=>{}`全部内容：user、isAuthenticated、isLoading、error、所有方法）；
   - `state`只是参数名，可以改成`s`，**不是你手动定义的变量**；
   - 功能：**筛选需要存入LocalStorage的字段，只保留user、isAuthenticated**；
3. 持久化规则：
   ✅ set修改`user/isAuthenticated` → 自动同步存入localStorage；
   ❌ set修改`isLoading/error` → 不在partialize里，**不进本地缓存，刷新变回初始false/null**。

## 三、刷新页面完整流程（串联set+state+persist）
1. 页面刷新，仓库先加载默认值：`user:null,isAuth:false...`；
2. persist从`auth-storage`读取LocalStorage里的`user、isAuthenticated`，**内部自动调用set覆盖初始值**；
3. `isLoading、error`无缓存，保留默认初始值；
4. 项目初始化执行`checkAuth()`：带着HttpOnly Cookie请求后端校验token；
   - token有效：set更新最新user；
   - token失效：set清空user、isAuthenticated，覆盖本地缓存。

## 四、关键知识点速记（复习专用）
1. `AuthState`：**类型图纸**，规定仓库有啥；
2. `(set)=>{}`：**仓库实体**，图纸落地实现；
3. `set`：改内存状态，触发persist缓存更新；
4. `partialize(state)`：state=全量仓库数据，筛选落地localStorage字段；
5. 只存user/isAuthenticated，剩余字段全是临时内存数据，刷新重置。

## 五、报错点复盘
`partialize(state)`不加`:AuthState` → TS识别state为any飘红，修正：
```ts
partialize: (state: AuthState) => ({user:state.user,isAuthenticated:state.isAuthenticated})
```