# Django 博客系统

一个基于 Django 的练手博客：邮箱验证码注册登录、发帖分类、评论、关键字搜索，后台用 admin 管理。数据库用的本机 MySQL 8。

## 能做什么

- 注册：邮箱 4 位验证码，存在 `CaptchaModel` 里，校验通过后立即删除，只能用一次
- 登录 / 退出：勾选「记住我」保持登录，不勾选则关浏览器即失效（`session.set_expiry(0)`）
- 首页文章列表，按发布时间倒序
- 文章详情页、评论（登录后才能评论，提交后重定向回详情）
- 发帖：必须登录，选分类后提交，成功返回 JSON 带新文章 id
- 搜索：按标题或正文包含关键字查询，复用首页模板展示结果
- admin 后台：文章、分类、评论三个模型已注册，可直接增删改

## 技术栈

- Django 5.2.14，Python 3.10.4
- MySQL 8，驱动 PyMySQL（`Django_Blog/__init__.py` 里 `install_as_MySQLdb()`）
- 模板渲染 + `static/` 静态文件
- 邮件：QQ 邮箱 SMTP，用于发送注册验证码

## 跑起来

前置条件：MySQL80 服务已启动、库 `blog` 已建好，然后按 `.env.example` 生成本地配置文件 `.env`，填自己的数据库密码和 QQ 邮箱授权码。

```powershell
cd E:\CS\pyDjango\study\DjangoProject
.\BlogVenv\Scripts\Activate.ps1
pip install -r requirements.txt

Copy-Item .env.example .env    # 然后编辑 .env，填 DB_PASSWORD、EMAIL_HOST_PASSWORD 等
python manage.py migrate
python manage.py runserver 8000
```

`.env` 由 `settings.py` 在启动时读取，没配 `DJANGO_SECRET_KEY` 会直接抛 `ImproperlyConfigured` 并提示生成方式。

第一次跑还需要建管理员：`python manage.py createsuperuser`。

### 启动后验证

- 打开 `http://127.0.0.1:8000/`，能看到文章列表
- `/auth/register/` 先点发送验证码，去邮箱收 4 位数字，再填表单注册
- `/auth/login/` 登录后访问 `/blog/pub` 能发帖；未登录访问会跳到登录页
- `/admin/` 用 superuser 进后台，能看到「博客 / 分类 / 评论」三张表

## 路由

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/` | 首页文章列表 |
| GET | `/search?q=` | 关键字搜索标题和正文 |
| GET | `/blog/detail/<blog_id>` | 文章详情 |
| GET / POST | `/blog/pub` | 发帖页面 / 提交发帖（返回 JSON） |
| POST | `/blog/comment/pub` | 发评论，完成后重定向回详情 |
| GET / POST | `/auth/login/` | 登录 |
| GET / POST | `/auth/register/` | 注册 |
| GET | `/auth/captcha/?email=` | 发送邮箱验证码 |
| GET | `/auth/logout/` | 退出登录 |
| — | `/admin/` | Django 后台 |

## 目录结构

```
DjangoProject/
├── manage.py
├── .env.example           配置模板，复制成 .env 后填真实值（.env 已被 git 忽略）
├── requirements.txt
├── Django_Blog/           settings / urls / wsgi / asgi
├── blog/                  文章、分类、评论：models / views / forms / urls / admin
├── blogauth/              注册、登录、邮箱验证码、CaptchaModel
├── templates/             首页、详情、发帖、登录、注册模板
├── static/                页面样式与脚本
└── BlogVenv/              虚拟环境（本地用，不应提交到仓库）
```

## 配置

全部集中在项目根目录的 `.env`，由 `settings.py` 启动时加载：

- `DJANGO_SECRET_KEY`：必填，`python -c "import secrets; print(secrets.token_urlsafe(50))"` 生成
- `DJANGO_DEBUG`、`DJANGO_ALLOWED_HOSTS`：调试开关和允许的域名
- `DB_NAME` / `DB_USER` / `DB_PASSWORD` / `DB_HOST` / `DB_PORT`：MySQL 连接
- `EMAIL_HOST` / `EMAIL_PORT` / `EMAIL_USE_TLS` / `EMAIL_HOST_USER` / `EMAIL_HOST_PASSWORD`：QQ 邮箱 SMTP，授权码不是登录密码

`.env` 已在 `.gitignore` 中，另有一个 `.env.example` 模板可以提交。
`LANGUAGE_CODE=zh-hans`、`TIME_ZONE=Asia/Shanghai`、`USE_TZ=False`，时间按本地时间存。

## 踩过的坑

- 配置全部走 `.env`：缺 `DJANGO_SECRET_KEY` 会直接报 `ImproperlyConfigured`，不会带着空密钥跑起来；根目录旧的 `my.cnf` 已经不被任何代码读取。
- MySQL 8 默认 `caching_sha2_password`，除了 PyMySQL 还要装 `cryptography`，并在 `__init__.py` 里 `pymysql.install_as_MySQLdb()`，否则认证直接报错。
- 验证码用 `update_or_create` 按邮箱覆盖，同一邮箱多次点击「发送」只保留最新一条，旧验证码自动失效。
- `blog/urls.py` 里 `blog/detail/<blog_id>` 和 `blog/pub` 这类前缀相同的路由要注意顺序，路径参数不要写成 `blog/<blog_id>`，否则会和 `blog/pub` 撞车。
- 评论视图用的是不带参数的 `@login_required()`，默认会跳 `/accounts/login/`。项目里没有这个路由，所以 `settings.py` 里补了 `LOGIN_URL = '/auth/login/'`，模板也按 `user.is_authenticated` 收起评论框，未登录只能看到「去登录」提示。
- 搜索接口原来直接取 `request.GET.get('q')`，不带参数访问 `/search` 会 `icontains(None)` 抛 500；现在空参数按「返回全部」处理。
