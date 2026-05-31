---
title: aidiary-config.py
published: 2026-05-30
description: 'config.py'
image: '/assets/desktop-banner/13.jepg'
tags: [自主学习]
category: '知识点'
draft: false 
lang: 'zh-CN'
---

# Settings配置类学习复习日志
## 文档说明
本文件是项目全局配置中心，基于`pydantic-settings`实现配置管理，**自动读取.env环境变量 > 系统环境变量 > 代码默认值**，全项目统一导入`settings`实例使用，区分开发/生产环境、密钥不硬编码。

## 一、头部导入注解
```python
"""
应用配置管理
使用 pydantic-settings 管理环境变量
"""
from typing import List                  # 列表类型注解，用于cors_origins返回列表
from pydantic import Field               # 字段定义：默认值、字段说明、必填标记
from pydantic_settings import BaseSettings, SettingsConfigDict
# BaseSettings：配置基类，自动加载.env、环境变量
# SettingsConfigDict：配置类的配置参数，控制.env读取规则
```

### 关键字段区分（必考）
1. `Field(..., description="xxx")`：**必填字段**，无默认值，必须在.env配置，缺值启动直接报错；
2. `Field(default=值, description="xxx")`：选填，未配置环境变量自动使用默认值。

## 二、类总览
```python
class Settings(BaseSettings):
# 下方分10大模块配置 + model_config配置规则 + 两个@property计算属性
# 最后全局实例 settings = Settings()
```

## 三、分模块逐段笔记
### 1. 基础应用配置（跨域、项目名称、调试开关）
```python
# ==================== 应用配置 ====================
app_name: str = Field(default="印记", description="应用名称")
app_version: str = Field(default="0.1.0", description="应用版本")
debug: bool = Field(default=False, description="调试模式")
allowed_origins: str = Field(
    default="http://localhost:5173,http://localhost:3000",
    description="允许的CORS源（逗号分隔）"
)
```
1. `app_name/app_version`：根路由`/`接口返回、OpenAPI文档标题读取；
2. `debug`：
    - True：开发环境，异常返回完整报错堆栈、FastAPI自动重载；
    - False：生产环境，统一500错误，关闭调试；
3. `allowed_origins`：字符串格式，多域名逗号隔开，前端Vite默认5173、旧Vue3000；
4. 配套@property（方法写做属性）：`cors_origins`自动拆分成列表，给跨域中间件`CORSMiddleware`使用。

### 2. 数据库配置（SQLAlchemy异步连接池）
```python
database_url: str = Field(default="sqlite+aiosqlite:///./yinji.db",description="数据库连接URL")
db_pool_size: int = Field(default=5,description="常驻连接数")
db_max_overflow: int = Field(default=10,description="临时溢出连接")
db_pool_timeout: int = Field(default=30,description="取连接超时秒数")
db_pool_recycle: int = Field(default=1800,description="连接回收30min")
```
1. 默认：**异步SQLite文件数据库**，生产替换`mysql+aiomysql://user:pwd@ip:3306/db`；
2. 连接池四参数速记：
- pool_size：固定长期空闲连接；
- max_overflow：高并发临时扩容上限；
- pool_timeout：拿不到连接等待30s报错；
- pool_recycle：30分钟强制回收，避免数据库空闲断连。

### 3. JWT登录鉴权配置（用户登录签发令牌）
```python
secret_key: str = Field(...,description="JWT密钥（必须设置）") # 必填
algorithm: str = Field(default="HS256", description="JWT算法")
access_token_expire_minutes: int = Field(default=10080,description="默认7天有效期")
```
1. `secret_key`：必填，**绝对不能写死代码**，存.env，泄露可伪造任意用户token；
2. HS256：对称加密，项目通用；
3. 10080min = 7天，token过期需重新登录。

### 4. SMTP邮箱配置（验证码、找回密码邮件发送）
```python
smtp_host: str = Field(...,description="SMTP服务器地址")#必填
smtp_port: int = Field(default=465,description="SSL邮箱端口")
smtp_secure: bool = Field(default=True,description="开启SSL")
smtp_email: str = Field(...,description="发件邮箱")#必填
smtp_password: str = Field(...,description="邮箱授权码")#必填
smtp_sender_name: str = Field(default="印记",description="发件昵称")
```
- 465=SSL加密端口（QQ/163邮箱标准），非SSL端口25；
- smtp_password≠登录密码，是邮箱服务商**第三方授权码**；
- @property `email_sender`：自动拼接 `印记 <xxx@qq.com>` 格式发件人。

```python
@property
def email_sender(self) -> str:
    if self.smtp_sender_name:
        return f"{self.smtp_sender_name} <{self.smtp_email}>"
    return self.smtp_email
```
> @property特性：调用`settings.email_sender`不加括号，像普通属性取值。

### 5. 初始化管理员配置（项目启动自动创建超级管理员）
```python
bootstrap_admin_email: str = Field(default="",description="管理员邮箱")
bootstrap_admin_password: str = Field(default="",description="管理员密码")
bootstrap_admin_username: str = Field(default="管理员",description="管理员昵称")
```
- .env填入邮箱密码 → 服务启动自动生成管理员；
- 为空则不自动创建，手动数据库添加账号。

### 6. 邮箱验证码防刷配置
```python
verification_code_expire_minutes: int = Field(default=5,description="验证码5分钟过期")
max_code_requests_per_5min: int = Field(default=3,description="5min最多3次获取验证码")
```
作用：接口限流，防止恶意刷邮箱。

### 7. DeepSeek大模型AI配置（日记AI分析、映记精灵）
```python
deepseek_api_key: str = Field(default="",description="密钥")
deepseek_base_url: str = Field(default="https://api.deepseek.com",description="接口地址")
deepseek_model: str = Field(default="deepseek-v4-flash",description="选用模型")
```
- 对接第三方AI接口，密钥配置在.env，为空则AI相关功能不可用。

### 8. 讯飞语音听写配置（语音转文字）
```python
xfyun_iat_appid: str = Field(default="")
xfyun_iat_api_key: str = Field(default="")
xfyun_iat_api_secret: str = Field(default="")
```
语音输入日记功能依赖，三个参数从讯飞开放平台申请。

### 9. StepFun阶跃星辰实时语音（AI语音对话、音色播报）
```python
stepfun_api_key: str = Field(default="",description="接口密钥")
stepfun_realtime_model: str = Field(default="stepaudio-2.5-realtime")
stepfun_realtime_voice: str = Field(default="qingchunshaonv",description="默认少女音色")
```
用于映记精灵实时语音对话。

### 10. Qdrant向量数据库配置（日记记忆、向量检索）
```python
qdrant_url: str = Field(default="",description="向量库地址")
qdrant_api_key: str = Field(default="",description="向量库密钥")
qdrant_collection: str = Field(default="yinji_diary_memory",description="向量集合名")
qdrant_vector_dim: int = Field(default=256,description="向量维度")
```
用来存储日记向量化数据，实现AI历史日记记忆检索。

### 11. 周报定时调度配置
```python
counselor_digest_weekday: int = Field(default=0,description="0=周一推送周报")
```
定时任务：每周固定日期给辅导员推送学生情绪周报。

## 四、model_config：配置加载规则（重点复习）
```python
model_config = SettingsConfigDict(
    env_file=".env",               # 从项目根目录.env文件读取配置
    env_file_encoding="utf-8",     # 配置文件编码
    case_sensitive=False,          # 大小写不敏感：secret_key ↔ SECRET_KEY
    extra="ignore"                 # .env多余参数自动忽略，不报错
)
```
1. 变量映射规则：类字段小写`secret_key` ↔ .env里大写`SECRET_KEY`；
2. 加载优先级：操作系统环境变量 > .env > 代码default默认值。

## 五、第二个@property：跨域列表转换
```python
@property
def cors_origins(self) -> List[str]:
    """解析CORS允许的源列表"""
    return [origin.strip() for origin in self.allowed_origins.split(",")]
```
- 原始`allowed_origins`是逗号分隔字符串，此属性自动切割、去空格，生成域名列表；
- 跨域中间件 `allow_origins=settings.cors_origins` 直接使用。

## 六、全局实例化
```python
settings = Settings()
```
项目其他文件导入方式：
```python
from app.core.config import settings
print(settings.app_name)
```

## 七、.env配置书写示例（实操复习）
```env
# JWT必填
SECRET_KEY=随机一串密钥
# SMTP必填
SMTP_HOST=smtp.qq.com
SMTP_EMAIL=xxx@qq.com
SMTP_PASSWORD=qq邮箱授权码
# 管理员初始化
BOOTSTRAP_ADMIN_EMAIL=admin@yinji.com
BOOTSTRAP_ADMIN_PASSWORD=123456
# AI密钥
DEEPSEEK_API_KEY=sk-xxx
```

## 八、开发/生产环境修改总结
1. **开发环境**
`debug=True`、数据库默认SQLite、allowed_origins保留本地localhost；
2. **生产环境**
`debug=False`、更换MySQL、allowed_origins改成线上域名、所有密钥存入.env不写代码。

## 九、易错点汇总
1. `Field(...)`必填，不配置.env启动报错；default是选填；
2. 邮箱密码是授权码≠登录密码；
3. allowed_origins是字符串，必须通过`cors_origins`转为列表才能给跨域中间件；
4. 第三方AI/向量库密钥为空，对应功能直接禁用。