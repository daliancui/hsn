# CoupleLink 后端部署指南 (Spring Boot)

您已经选择了 **Scheme B (专业版)** 部署方案。本项目已经为您准备了 Spring Boot 后端的脚手架代码。

## 目录结构
在 `backend-scaffold` 文件夹中，您会找到以下文件：

- **pom.xml**: Maven 项目配置文件，包含 Spring Boot, MySQL, MyBatis-Plus, JWT 等依赖。
- **src/main/resources/application.yml**: 后端配置文件（数据库连接等）。
- **src/main/java/...**: Java 源代码示例（User实体, AuthController等）。
- **sql/schema.sql**: 数据库建表语句。

## 部署步骤

### 1. 准备 Java 开发环境
确保您的电脑安装了：
- **JDK 17** 或更高版本
- **Maven** 3.x
- **MySQL** 8.x
- **IntelliJ IDEA** (推荐) 或 Eclipse

### 2. 初始化后端项目
1. 将 `backend-scaffold` 文件夹复制出来，重命名为 `couplelink-backend`。
2. 使用 IntelliJ IDEA 打开该文件夹（File -> Open -> 选择 pom.xml）。
3. 等待 Maven 下载所有依赖。

### 3. 配置数据库
1. 在您的 MySQL 中创建一个名为 `couplelink` 的数据库。
2. 运行 `sql/schema.sql` 中的 SQL 语句创建表。
3. 打开 `src/main/resources/application.yml`，修改数据库密码：
   ```yaml
   spring:
     datasource:
       password: 您的真实密码
   ```

### 4. 完善 Java 代码
脚手架仅提供了核心结构的示例，您需要根据业务逻辑补全 Service 层和 Controller 层。
例如，在 `AuthController.java` 中，目前的 `login` 方法是模拟的，您需要实现真实的数据库查询和 JWT 生成。

### 5. 运行后端
在 IDEA 中运行 `CoupleLinkApplication.java`。后端默认运行在 `http://localhost:8080`。

### 6. 前端对接
前端代码已经为您准备好了对接接口 `src/services/realApi.ts`。

1. 打开前端项目中的 `src/services/mockApi.ts`。
2. 您可以将 `src/context/AuthContext.tsx` 和其他组件中的 `import { api } from '@/services/mockApi'` 改为引入 `realApi`。
   或者，为了方便，可以直接修改 `mockApi.ts`，将其内容替换为 `realApi.ts` 的内容。
3. 确保前端 `.env` 或 `axiosInstance.ts` 中的 `baseURL` 指向您的后端地址（默认为 `http://localhost:8080/api`）。

## 异地联机
当您在本地电脑成功运行了 Java 后端和 React 前端后：
1. **内网穿透**：使用 ngrok 或 cpolar 将您的 8080 端口暴露到公网。
2. **云服务器部署**：将 Java jar 包运行在阿里云/腾讯云服务器上，并将 MySQL 也部署在云端。

祝您开发愉快！
