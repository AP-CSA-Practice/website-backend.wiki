# Spring Boot 後端開發環境設置指南

## 1. 確認 Java 安裝

```bash
java -version
javac -version
```

---

## 2. 安裝開發工具

### 推薦選項：IntelliJ IDEA Community Edition

- 前往 JetBrains 官網
- 下載免費的 Community Edition
- 安裝後會自動支援 Spring Boot

### 替代選項：Visual Studio Code

```bash
# 需要安裝 Java 相關擴充套件
- Extension Pack for Java
- Spring Boot Extension Pack
```

---

## 3. 建立 Spring Boot 專案

### 方法一：使用 Spring Initializr（推薦）

- 前往 [Spring Initializr](https://start.spring.io)

#### 設定如下：

- **Project**: Maven  
- **Language**: Java  
- **Spring Boot**: 3.2.x（最新穩定版）  
- **Group**: `com.example`  
- **Artifact**: `demo`  
- **Packaging**: Jar  
- **Java**: 17 或 21  

#### 新增依賴項：

- Spring Web  
- Spring Boot DevTools  
- Spring Data JPA（如果需要資料庫）  
- H2 Database（測試用資料庫）  

點擊「Generate」下載專案。

---

## 4. 匯入並執行專案

```bash
# 解壓縮下載的檔案
cd demo

# 執行專案
./mvnw spring-boot:run
```

