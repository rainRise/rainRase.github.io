---
title: aidiary-auth.py-auth_service.py
published: 2026-05-30
description: 'auth.py | auth_service.py'
image: '/assets/desktop-banner/14.jepg'
tags: [自主学习]
category: '知识点'
draft: false 
lang: 'zh-CN'
---

# ***FastAPI认证模块学习日志***

## 一、可直接复制复用代码清单
以下代码为行业通用模板：
1. Cookie工具：`_set_auth_cookies`、`_clear_auth_cookies`；
2. 滑块验证码：`/captcha`、`/captcha/verify`全套接口；
3. 令牌刷新：`/refresh`刷新access_token接口；
4. 用户信息：`/logout`登出、`/me`获取当前用户接口。
> 复用原因：HttpOnly Cookie配置、双Token刷新是成熟标准化鉴权方案，绝大多数后端项目通用。

## 二、四项必懂核心逻辑（理解原理，不用记代码）
1. **Cookie环境配置区分**
开发环境`secure=False`；项目上线启用HTTPS后必须改为`True`，否则浏览器无法存储Cookie；`httponly=True`禁止前端JS读取Cookie，规避XSS漏洞窃取refresh_token。
2. **双Token刷新规范（重点）**
refresh_token仅保存在Cookie，不在响应体返回；刷新接口凭借refresh只生成新access_token，refresh不轮换更新；JWT载荷通过`type`区分access/refresh，避免令牌混用冒充刷新。
3. **人机验证码双模式**
新版流程：前端滑块验证→获取ticket→发送验证码携带ticket核销；兼容旧版：前端直接上传captcha_token完成校验；后续前端交互改版仅修改此处校验逻辑。
4. **分层开发思想**
Router接口层：参数校验、限流、验证码校验、Cookie设置、抛出异常；数据库增删改查、注册改密等业务逻辑封装在auth_service，路由不操作SQL；迭代业务只修改service，接口代码无需改动。



# auth认证路由整体+分模块学习
## 一、整体概括
这是项目**整套账号身份接口层**，统一挂载在`/api/v1/auth`，包揽全平台账号生命周期：**人机验证码→邮箱验证码→注册、验证码登录、密码登录、重置密码、刷新token、登出、获取个人信息**。
整体分层架构：
1. **本层（router接口）**：参数接收、限流、人机校验、Cookie写入/清除、调用service、组装token、异常抛出；
2. **下层auth_service**：数据库操作、验证码存取、密码校验、注册入库（业务逻辑剥离，接口只做转发）；
3. **底层security**：前面学的JWT签发、密码哈希工具。

**三大核心设计亮点**
1. **双登录模式**：验证码登录 + 密码登录；
2. **双Token+HttpOnly Cookie**：access返回body+写入Cookie，refresh只存HttpOnly Cookie，前端不用JS操作令牌，防XSS窃取；
3. **全链路风控**：滑动人机验证码 + 接口限流 + 邮箱验证码三层防护，防刷短信、恶意注册撞库；
4. **两套接口路径**：原有动作路径`/register`+REST规范别名`/registration-codes`，兼容新旧前端。

整体代码划为5大块：工具函数 → 滑动验证码接口 → 邮箱验证码+注册+登录+改密 → 刷新/登出/个人信息 → REST兼容别名路由。

## 二、分模块拆解
### 模块1：顶部导入 + APIRouter初始化
导入：
- 路由、依赖、数据库会话、Pydantic入参模型（schemas）；
- 安全工具（生成token）、限流、人机验证码服务、用户Model；
```python
router = APIRouter(prefix="/auth", tags=["认证"])
```
统一前缀，最后拼接`/api/v1/auth/xxx`。

### 模块2：三个内部工具函数（接口反复复用，核心）
#### 1. _set_auth_cookies
登录/注册成功后执行：
- `access_token、refresh_token`同时存入**HttpOnly Cookie**；
- secure=False（本地开发），上线HTTPS改成True，否则浏览器无法存储Cookie；httponly=True禁止前端 JS 读取 Cookie;samesite=lax防跨站Cookie窃取；
- 两个Cookie分别配置过期时间（access分钟级、refresh7天）；
- refresh_token 仅保存在 Cookie，不在响应体返回；刷新接口凭借 refresh 只生成新 access_token，refresh 不轮换更新；JWT 载荷通过type区分 access/refresh，避免令牌混用冒充刷新。
> 作用：前端浏览器自动携带Cookie，既可Header Bearer鉴权、又能Cookie鉴权，对应main里文档标注的两种鉴权方式。

#### 2. _clear_auth_cookies
登出/刷新失败：删除两个Cookie，实现前端退出登录。

#### 3. _verify_captcha_from_request
**统一人机校验逻辑（全发码接口共用）**
两套验证码方案：
1. 新版（滑块）：前端先调用`/captcha/verify`拿到`captcha_ticket`，发验证码时携带ticket直接核销（前端页面先弹出滑块验证码，拖动通过，后端校验滑块成功，生成一次性票据 ticket 返回前端，用户填手机号、点获取验证码，请求必须带上刚才的 ticket，后端先核销 ticket（核销一次立即作废），核销成功才下发短信验证码）；
2. 旧版（图形验证码）：前端直接传`captcha_token+滑动参数`实时校验；
校验失败直接抛400，拦截刷验证码请求。

### 模块3：滑动验证码接口（防刷第一层）
1. `GET /captcha`：后端生成滑动缺口数据返回前端；
2. `POST /captcha/verify`：前端提交滑动坐标，校验成功返回短期`ticket`（5分钟有效期）；
> 业务逻辑：想要获取邮箱验证码，必须先过滑块验证。

### 模块4：全业务接口（注册/登录/重置密码全流程）
#### 分组1：注册链路
`send-code(发注册验证码) → verify(验证码预校验) → register(正式注册)`
1. 发码：先限流→滑块校验→调用service发送邮箱验证码；
2. 验证码预校验：只核对验证码正确性，不创建账号；
3. 注册：校验验证码通过 → service创建用户（密码自动argon2加密）→ 生成access+refresh双token → 返回JSON+写入Cookie。

#### 分组2：登录两条路线
1. **验证码登录**：`send-code → /login`，凭邮箱+验证码登录；
2. **密码登录**：`/login/password`，邮箱+明文密码，底层`auth_service`调用`verify_and_update_password`，旧密码自动升级哈希；
两条登录成功逻辑一致：生成双token、返回用户信息、写入Cookie。

#### 分组3：重置密码链路
`send-code → reset-password`：验证码核验后，新密码哈希入库覆盖旧密码。

#### 分组4：令牌相关三大接口
1. `/refresh`（重点）：
前端access过期（401）自动调用，**只从Cookie拿refresh_token**：
- 解码refresh，校验type=refresh、用户状态正常；
- 只生成**新access_token**，refresh沿用旧的不更换；
- 新access更新Cookie；
> 好处：不用重新登录，无感续期。
2. `/logout`：需要登录态（Depends当前用户），清空Cookie实现退出。
3. `/me`：Depends鉴权后返回当前登录人信息，前端首页拉用户信息。

#### 分组5：测试接口 `/test-email`
仅debug开发环境可用，用来测试邮箱发送，生产环境禁用。

### 模块5：REST别名路由
同一接口写两套路由地址：
- 旧风格：`/register、/login/password`；
- REST资源风格：`/password-sessions、/token-refreshes`；
**复用原有接口函数**，不用重复写逻辑，适配不同前端项目接口规范。

## 三、整条账号业务流程串讲
### 1.新用户注册
前端获取滑块 → 滑动校验拿ticket → 调用发注册验证码（带ticket过校验）→ 收邮箱6位码 → 验证码预校验 → 提交邮箱+验证码+密码完成注册 → 后端生成双token，返回数据+种下Cookie → 自动登录。

### 2.密码登录
前端填邮箱密码 → 接口校验 → service比对密码，老旧密码自动升级Argon2 → 下发双token+Cookie。

### 3.token过期续登
接口返回401 → 前端静默调用`/refresh` → 从Cookie取出refresh换新access → 新access写入Cookie，继续访问页面。

### 4.忘记密码
滑块验证→发重置验证码→填验证码+新密码→后端更新密码哈希。

## 四、总结
1. HttpOnly Cookie作用：JS无法读取Cookie，防止XSS盗refresh_token；
2. refresh只用来换access，不能当access去请求业务接口（payload带type区分）；
3. 三层防刷：滑块验证码→接口限流→邮箱验证码时效；
4. 登录成功两件事：返回access到响应体 + access/refresh写入Cookie。

---

# ***AuthService 认证模块学习复习日志***
> 整体架构：** 路由→AuthService服务层→ORM模型(User/VerificationCode)→DB会话→邮件服务→JWT工具**
> 核心5大功能：发验证码｜校验验证码｜注册｜验证码登录｜密码登录｜重置密码｜生成Token


## 学习日志总览
1. 工具静态方法（时区处理，解决时间对比报错）
2. send_verification_code 发送验证码（重点：flush+事务回滚）
3. verify_code 验证码校验
4. register 用户注册（注册+核销验证码）
5. login 验证码登录
6. login_with_password 密码登录
7. reset_password 密码重置
8. create_token JWT生成

---
## 一、头部导入 + 全局说明
```python
"""
认证服务
处理用户注册、登录、验证码等业务逻辑
分层：
1. Model：User、VerificationCode 数据库映射类(ORM，后端映射数据表)
2. Service：AuthService 业务逻辑层，所有接口的逻辑写在这里
3. 工具包：密码哈希、JWT生成、邮箱发送
"""
from datetime import datetime, timedelta, timezone
from typing import Optional, Tuple  # Tuple固定格式返回：(bool,提示,可选用户)
from sqlalchemy import select, and_
from sqlalchemy.ext.asyncio import AsyncSession # db数据库会话对象

# 模型：User用户表、VerificationCode验证码表（后端映射数据库真实表）
from app.models.database import User, VerificationCode
# 安全工具：密码加密、校验密码、生成JWT令牌
from app.core.security import get_password_hash, verify_and_update_password, create_access_token
# 配置：读取配置文件(5分钟最多发几条、验证码过期分钟数)
from app.core.config import settings
# 邮件服务：单独抽离发邮件逻辑
from app.services.email_service import email_service

# 全局实例，控制器直接导入调用：auth_service.方法()
auth_service = AuthService()
```

## 二、静态时区工具 _utc_now / _ensure_aware_utc
```python
class AuthService:
    """认证服务类，所有登录注册验证码逻辑全在这个类"""

    @staticmethod
    def _utc_now() -> datetime:
        """统一UTC时间，防止本地时区和数据库时区不一致导致过期判断出错"""
        return datetime.now(timezone.utc)

    @staticmethod
    def _ensure_aware_utc(dt: datetime) -> datetime:
        """兼容旧脏数据，没有时区的时间统一转为UTC"""
        if dt.tzinfo is None:
            return dt.replace(tzinfo=timezone.utc)
        return dt.astimezone(timezone.utc)
```
### 复习要点
> 验证码过期判断必须统一时区，不然明明没过期代码判定过期

## 三、send_verification_code 发送验证码【重点｜flush/commit/rollback】
```python
async def send_verification_code(
    self,
    db: AsyncSession,
    email: str,
    code_type: str # register注册 / reset重置密码
) -> Tuple[bool, str]:
    """返回固定二元元组(成功布尔,消息字符串)"""
    # 1、限流：查询近5分钟同邮箱同类型未使用验证码
    five_minutes_ago = self._utc_now() - timedelta(minutes=5)
    result = await db.execute(
        select(VerificationCode).where(
            and_(
                VerificationCode.email == email,
                VerificationCode.type == code_type,
                VerificationCode.created_at >= five_minutes_ago,
                VerificationCode.used == False # 只查未使用
            )
        )
    )
    # scalars()：剥掉查询自带元组包装，直接返回模型对象列表（丢掉元组包装）
    recent_codes = result.scalars().all()

    # 超过配置的次数，直接返回频繁
    if len(recent_codes) >= settings.max_code_requests_per_5min:
        return False, "请求过于频繁，请稍后再试"

    # 注册场景：邮箱不能已存在
    if code_type == "register":
        existing_user = await db.execute(select(User).where(User.email == email))
        # scalar_one_or_none：查到=User对象，查不到=None；if判空
        if existing_user.scalar_one_or_none():
            return False, "该邮箱已注册"
    # 重置密码：邮箱必须已注册
    if code_type == "reset":
        existing_user = await db.execute(select(User).where(User.email == email))
        if not existing_user.scalar_one_or_none():
            return False, "该邮箱未注册"

    # 生成6位随机验证码
    code = email_service.generate_code()
    # 过期时间 = 当前UTC + 配置分钟
    expires_at = self._utc_now() + timedelta(minutes=settings.verification_code_expire_minutes)

    # ========== 核心事务逻辑：先缓存入库、发邮件失败回滚 ==========
    # 1.在内存创建验证码对象，数据库无数据
    verification_code = VerificationCode(
        email=email,
        code=code,
        type=code_type,
        expires_at=expires_at
    )
    # 2.加入db会话缓存（剪贴板，没存库）
    db.add(verification_code)
    # 3.flush：临时执行SQL插入，数据库临时出现数据、回填id，不正式保存(没commit)
    await db.flush()

    # 调用邮件服务发送验证码
    email_sent = await email_service.send_verification_email(email, code, code_type)

    if not email_sent:
        # 发邮件失败：回滚事务，撤销flush临时插入的数据，数据库不留验证码
        await db.rollback()
        return False, "发送邮件失败，请稍后重试"
    # 发邮件成功：正式落地入库，永久保存
    await db.commit()
    return True, "验证码已发送到您的邮箱"
```
### 复习关键
1. `scalars()`：去除查询结果外层元组`(对象,)`，直接拿到`[对象]`
2. `flush`：临时写入、拿主键ID、**不落地**；`commit`永久入库；`rollback`撤销所有未提交
3. 设计目的：邮件发送失败→回滚，不占用用户当日发送额度

## 四、verify_code 验证码校验
```python
async def verify_code(
    self,
    db: AsyncSession,
    email: str,
    code: str,
    code_type: str
) -> Tuple[bool, str]:
    # 查询对应邮箱+验证码+类型+未使用，按创建时间倒序（最新一条）
    result = await db.execute(
        select(VerificationCode).where(
            and_(
                VerificationCode.email == email,
                VerificationCode.code == code,
                VerificationCode.type == code_type,
                VerificationCode.used == False
            )
        ).order_by(VerificationCode.created_at.desc())
    )
    # 最多一条，查到对象/查不到None
    verification_code = result.scalar_one_or_none()

    # 无记录：验证码错误
    if not verification_code:
        return False, "验证码错误"
    # 过期时间 < 当前时间 = 过期
    if self._ensure_aware_utc(verification_code.expires_at) < self._utc_now():
        return False, "验证码已过期"
    # 校验通过
    return True, "验证码正确"
```

## 五、register 注册【核销验证码used=True重点】
```python
async def register(
    self,
    db: AsyncSession,
    email: str,
    password: str,
    code: str,
    username: Optional[str] = None
) -> Tuple[bool, str, Optional[User]]:
    """返回三元元组(状态,提示,用户对象/None)"""
    # 第一步：调用验证码校验函数
    success, message = await self.verify_code(db, email, code, "register")
    if not success:
        return False, message, None

    # 二次校验邮箱是否注册
    existing_user = await db.execute(select(User).where(User.email == email))
    if existing_user.scalar_one_or_none():
        return False, "该邮箱已注册", None

    # 内存构建用户对象，密码加密存哈希不存明文
    user = User(
        email=email,
        password_hash=get_password_hash(password),
        username=username
    )
    db.add(user)
    await db.commit()    # 用户正式入库
    await db.refresh(user)# 从数据库刷新用户信息，回填id

    # 找到刚才用过的验证码，标记used=True作废（一个验证码只用一次）
    result = await db.execute(
        select(VerificationCode).where(
            and_(VerificationCode.email == email,VerificationCode.code == code,VerificationCode.type == "register")
        )
    )
    verification_code = result.scalar_one_or_none()
    if verification_code:
        verification_code.used = True # 修改对象属性，db自动记录修改
        await db.commit() # 提交更新

    # 返回用户对象给上层，用来生成token
    return True, "注册成功", user
```
> 知识点：`used=True` 验证码作废，防止重复使用

## 六、login 验证码登录
```python
async def login(
    self,
    db: AsyncSession,
    email: str,
    code: str
) -> Tuple[bool, str, Optional[User]]:
    # 校验登录类型验证码
    success, message = await self.verify_code(db, email, code, "login")
    if not success:
        return False, message, None

    # 查询用户
    result = await db.execute(select(User).where(User.email == email))
    user = result.scalar_one_or_none()
    if not user:
        return False, "用户不存在", None
    # is_active：用户启用状态，False=账号封禁无法登录
    if not user.is_active:
        return False, "用户已被禁用", None

    # 核销验证码
    verification_code_result = await db.execute(
        select(VerificationCode).where(
            and_(VerificationCode.email == email,VerificationCode.code == code,VerificationCode.type == "login")
        )
    )
    verification_code = verification_code_result.scalar_one_or_none()
    if verification_code:
        verification_code.used = True
        await db.commit()

    return True, "登录成功", user
```
> `is_active` 用户状态字段，账号冻结开关

## 七、login_with_password 密码登录
```python
async def login_with_password(
    self,
    db: AsyncSession,
    email: str,
    password: str
) -> Tuple[bool, str, Optional[User]]:
    # 查用户
    result = await db.execute(select(User).where(User.email == email))
    user = result.scalar_one_or_none()
    if not user:
        return False, "邮箱或密码错误", None
    if not user.is_active:
        return False, "用户已被禁用", None

    # 校验密码：明文→和库中哈希比对，兼容旧哈希自动升级
    password_ok, updated_hash = verify_and_update_password(password, user.password_hash)
    if not password_ok:
        return False, "邮箱或密码错误", None

    # 密码哈希升级则更新入库
    if updated_hash:
        user.password_hash = updated_hash
        await db.commit()

    return True, "登录成功", user
```

## 八、reset_password 重置密码
```python
async def reset_password(
    self,
    db: AsyncSession,
    email: str,
    code: str,
    new_password: str
) -> Tuple[bool, str]:
    # 校验重置类型验证码
    success, message = await self.verify_code(db, email, code, "reset")
    if not success:
        return False, message

    result = await db.execute(select(User).where(User.email == email))
    user = result.scalar_one_or_none()
    if not user:
        return False, "用户不存在"

    # 修改密码哈希
    user.password_hash = get_password_hash(new_password)
    await db.commit()

    # 核销验证码
    verification_code_result = await db.execute(
        select(VerificationCode).where(
            and_(VerificationCode.email == email,VerificationCode.code == code,VerificationCode.type == "reset")
        )
    )
    verification_code = verification_code_result.scalar_one_or_none()
    if verification_code:
        verification_code.used = True
        await db.commit()

    return True, "密码重置成功"
```

## 九、create_token 生成JWT令牌
```python
def create_token(self, user: User) -> str:
    """传入用户对象，生成JWT字符串令牌"""
    # token载荷：sub存用户id，email用户邮箱，加密存入令牌
    token_data = {"sub": str(user.id), "email": user.email}
    # 调用工具加密生成token字符串返回给前端
    return create_access_token(token_data)
```
> 登录成功拿到user → 调用create_token生成token → 返回前端保存

# 复习思维导图
```
前端请求 → 路由接收参数 → AuthService.xxx(db,参数)
    1.发验证码：限流→判邮箱→add+flush→发邮件→失败rollback/成功commit
    2.校验验证码：查库→判空/过期→返回结果
    3.注册：验验证码→建用户入库→used=True核销验证码
    4.登录：验证码/密码校验→is_active校验→核销验证码→返回user生成token
```


