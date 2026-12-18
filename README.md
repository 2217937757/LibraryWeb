# LibraryWeb · 图书管理系统

一个基于 **Java Web（JSP + JDBC + MySQL）** 的图书管理系统课程设计/练习项目。实现了用户登录注册、书籍管理、借阅归还、留言等典型图书馆业务功能。

> 这是学习阶段的 Web 项目，采用传统 JSP 页面直接连接数据库的方式，未使用 Spring 等框架，适合作为 Java Web 入门示例。

## 功能

- **用户模块**：登录、注册、用户管理（区分普通用户 / 管理员）
- **图书模块**：书籍列表、添加图书、删除图书
- **借阅模块**：借出图书、归还图书、查看个人借阅记录
- **留言模块**：查看留言、删除留言

## 技术栈

| 层 | 技术 |
| --- | --- |
| 视图 | JSP + HTML + CSS |
| 数据库访问 | JDBC（`mysql-connector-java-8.0.21.jar`） |
| 数据库 | MySQL（`LibraryWeb.sql` 建库建表脚本） |
| 部署 | Servlet 容器（如 Tomcat 9，对应 `web.xml` 的 Servlet 4.0 规范） |

## 目录结构

```
LibraryWeb/
└─ WebContent/                 # Web 应用根目录
   ├─ index.jsp                # 首页（登录 / 注册入口）
   ├─ userLogin.jsp            # 用户登录
   ├─ userRegister.jsp         # 用户注册
   ├─ userManagement.jsp       # 用户管理
   ├─ LoginResult.jsp          # 登录验证
   ├─ RegistResult.jsp         # 注册验证
   ├─ books.jsp                # 书籍列表
   ├─ addBook.jsp              # 添加书籍
   ├─ borrow.jsp               # 借出逻辑
   ├─ returnBook.jsp           # 归还书籍
   ├─ deleteBook.jsp           # 删除书籍
   ├─ userBorrowedBooks.jsp    # 个人借阅表
   ├─ messages.jsp             # 留言列表
   ├─ deleteMessage.jsp        # 删除留言
   ├─ deleteUser.jsp           # 删除用户
   ├─ LibraryWeb.sql           # 建库 / 建表 / 初始化数据脚本
   ├─ 书籍列表.xlsx            # 初始书籍数据
   ├─ 说明.md                  # 原始文件说明
   ├─ css/                     # 样式表
   └─ WEB-INF/
      ├─ web.xml               # Web 应用配置
      └─ lib/mysql-connector-java-8.0.21.jar   # MySQL JDBC 驱动
```

## 本地运行

1. 安装 MySQL，执行 `WebContent/LibraryWeb.sql` 创建 `library` 数据库及表（含默认管理员 `admin/admin`）。
2. 将 `WebContent` 目录部署到 Tomcat 的 `webapps` 下（可命名为 `LibraryWeb`）。
3. 按代码中的数据库连接配置修改 JDBC URL / 账号 / 密码（若连接信息写在 JSP 中，请检查各 JSP 的连接串）。
4. 启动 Tomcat，访问 `http://localhost:8080/LibraryWeb/`。

## 数据库

`LibraryWeb.sql` 会自动创建：
- `users` 表：`id / username / password / user_type`（含管理员账户 `admin`）
- `books` 表：`id / title / author / type / status`（status 默认「在库」）

初始书籍数据可参考 `书籍列表.xlsx`。

## 安全提示

本项目为学习示例，存在明文密码、无参数化查询等典型教学项目问题，**请勿直接用于生产环境**。

## 许可证

仅供学习与交流使用。
