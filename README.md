# Campus-convenience-store 校园小卖铺管理系统
> 基于 `SpringBoot` + `Vue.js` 实现的校园小卖铺双角色管理系统，包含管理员后台与消费者前端，支持完整商品交易、订单履约、数据统计业务闭环。
## 项目简介
本项目针对校园小卖铺业务场景设计并实现了管理员 / 消费者双角色权限系统，完成从用户注册登录、商品管理、购物车、订单结算到发货收货的全流程业务闭环。系统具备清晰的前后端分离架构、稳定的数据交互能力与完善的业务模块，可直接应用于小型零售、便利店、校园商铺等场景。
## 页面展示
### 用户端商品主页
<img width="1860" height="873" alt="6 5" src="https://github.com/user-attachments/assets/b4bf0895-f8d0-4a2a-a9b6-65bdca784af6" />
<img width="1860" height="873" alt="6 6" src="https://github.com/user-attachments/assets/5cac66da-6c8e-422e-9de6-4bc12617f4d2" />
<img width="1860" height="873" alt="6 8" src="https://github.com/user-attachments/assets/1e927d2a-59f7-498d-b698-3608ffaa58b0" />

### 管理员端后台管理页
<img width="1860" height="873" alt="6 3" src="https://github.com/user-attachments/assets/54be03f8-4485-4ea3-a60d-2a12a1ac95de" />
<img width="1860" height="873" alt="6 2" src="https://github.com/user-attachments/assets/ed5d12e8-cfa6-45f9-a4db-bcb54e59ffa2" />

## 技术栈
### 后端
`Java (JDK 21)`

`Spring Boot`

`Maven` 项目构建与依赖管理

`MySQL`（UTF-8 编码）

`RESTful API` 接口设计

### 前端
`Vue.js`

`npm` 依赖管理

### 数据库
`MySQL 8.0+`

字符集：`UTF-8`

包含用户、商品、购物车、订单、订单履约等核心数据表
## 核心功能
### 消费者端
用户注册、登录、身份鉴权

商品浏览、搜索、加入购物车

购物车管理、订单结算、支付模拟

查看订单状态、确认收货
### 管理员端
商品信息录入、编辑、上下架管理

订单管理：发货、订单状态更新

订单履约全流程跟踪

后台数据统计与业务概览

业务架构亮点

完整电商 / 零售交易链路

前后端分离，接口标准化

双角色权限控制，安全可靠

高内聚低耦合模块化设计
## 项目结构
```plaintext
Campus-convenience-store/
├── code2026/           # 后端 SpringBoot 项目
├── code2026.sql        # 数据库初始化脚本
├── README.md           # 项目说明文档
```
## 快速启动
### 1. 导入数据库
执行
```plaintext
code2026.sql
```
初始化数据库与数据表。
### 2. 启动后端
进入 `code2026` 目录，使用 `Maven` 构建：
```plaintext
mvn spring-boot:run
```
### 3. 启动前端
进入前端目录，安装依赖并运行：
```plaintext
npm install
npm run dev
```
### 4. 访问系统
消费者前端：http://localhost:8260

管理员后台：http://localhost:5503/admin
