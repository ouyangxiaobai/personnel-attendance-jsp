# 人事与考勤管理系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/50686) · [GitHub](https://github.com/ouyangxiaobai/personnel-attendance-jsp) · [Gitee](https://gitee.com/asdfasdasdfe/personnel-attendance-jsp)

系统按部门经理、员工和管理员划分功能。部门信息关联员工档案，签到、请假、考勤和工资查询分别对应独立记录。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 用户登录

![用户登录](docs/1.png)

### 用户注册

![用户注册](docs/2.png)

### 部门分类管理

![部门分类管理](docs/3.png)

### 后台信息维护

![后台信息维护](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 11 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE jspmkw986 CHARACTER SET utf8mb4;
USE jspmkw986;
SOURCE schema.sql;
~~~

## 部署应用

使用 JDK 8 和 Maven，在 [config.properties](src/main/resources/config.properties) 配置 jdbc_username、jdbc_password 与 jdbc_url。运行 `mvn clean package`，将 target/jspmkw986.war 部署至 Tomcat 8.5。固定口令重置接口已关闭，地图组件需自行配置密钥。

若 Tomcat 使用 8080 端口，部署上下文设为 `/jspmkw986`，访问 `http://localhost:8080/jspmkw986/`。
请勿将本机数据库口令提交到仓库。

## 功能检查

创建测试部门、经理和虚构员工。提交一次签到和请假申请，切换经理账号核对记录，再检查 yuangongkaoqin 中的考勤情况。不要使用真实工资或员工信息。

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
