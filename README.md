# cardboxShop｜NBA 卡包商城與 Java/JSP 資安加固專案

**以 Java/JSP 與 MySQL 建置之電商平台，並針對傳統課程專案常見認證、Session、CSRF 與模板風險進行系統性資安加固。**｜2025 網路程式設計期末專案

> **定位與限制**：本專案為課程電商系統之資安加固原始碼備份。商品瀏覽、會員註冊／登入與商品評論皆已於本機展示環境驗證；正式金流結帳與完整後台操作仍待完整驗收。歷史會員與交易紀錄已移除，不附帶硬編碼資料庫密碼。

---

## 專案概述（Project Overview）

**NBA 卡包商城（cardboxShop）** 是一個以 Java/JSP、Servlet 與 MySQL 開發的垂直領域電商網站，提供球員卡、卡盒與周邊配件之分類瀏覽、搜尋、會員認證、購物車結帳、商品評論留言板及管理後台。

在完成基礎電商功能後，本專案進一步針對傳統 JSP 專案常見的安全弱點（明文／弱雜湊密碼、Session 固定攻擊、跨站請求偽造 CSRF、任意 JSP include 與未保護維護路徑）進行全面盤點與加固。

---

## 開發目的（Motivation & Purpose）

許多校園或初階 Java/JSP 課程專題僅聚焦「功能可運作」，往往忽略密碼儲存強度、登入後 Session 重發、管理後台 CSRF 防護與資料庫連線憑證管理。本專案的目的在於將真實 Web Application Security 防護實踐導入既有的電商系統，驗證如何在不破壞業務邏輯的前提下收斂攻擊面。

---

## 主要功能（Key Features）

| 功能 | 說明 | 狀態 |
|---|---|---|
| 商品分類與篩選 | 球員卡、NBA 卡盒、卡片周邊與限量特別商品展示與條件篩選 | Implemented |
| 會員系統 | 會員註冊、登入、密碼變更與 PBKDF2-HMAC-SHA256 安全雜湊 | Implemented |
| 購物車與結帳流程 | 商品加入購物車、數量管理與結帳介面 | Implemented (待完整驗收) |
| 商品評論留言板 | 會員發表商品評價與評論統計顯示 | Implemented |
| 管理員後台 | 商品上下架狀態更新、訂單清單與詳情管理 | Implemented (CSRF 保護) |

---

## 加固前 vs 加固後（Before vs After）

| 安全面向 | 加固前（傳統課程 JSP 做法） | 加固後（本專案資安實作） |
|---|---|---|
| **密碼儲存機制** | 常見明文或未加鹽單次雜湊，資料庫外洩即全數暴露 | 改用加鹽 **PBKDF2-HMAC-SHA256（600,000 次迭代）**，並附 [`disable_legacy_passwords.sql`](src/main/sql/disable_legacy_passwords.sql) 停用舊格式 |
| **Session 安全性** | 登入沿用舊 Session ID，Cookie 缺乏保護，易遭 Session Fixation | 登入成功後重發 Session ID、啟用 `HttpOnly` Cookie，登入後僅允許轉向白名單商城頁 |
| **CSRF 與寫入驗證** | 購物車、評論與後台表單缺乏來源與 Token 檢查 | 前台寫入強制同源 POST；後台商品、訂單與付款表單驗證管理員身分與專用 CSRF Token |
| **模板與路徑攻擊面** | 殘留可接受自訂 JS/CSS 或動態 JSP include 路徑之舊模板與批次維護頁 | 移除危險舊模板，於 [`web.xml`](src/main/webapp/WEB-INF/web.xml) 封鎖舊網址與高風險維護頁面 |
| **資料庫憑證管理** | JDBC 連線密碼硬編碼於原始碼中 | 改由環境變數（`NBA_DB_URL` / `NBA_DB_USER` / `NBA_DB_PASSWORD`）注入 |

---

## 系統畫面（Screenshots）

![NBA 卡包商城首頁](docs/screenshots/home.png)

| NBA 球員卡列表 | NBA 卡盒專區 |
|---|---|
| ![球員卡列表](docs/screenshots/cards.png) | ![卡盒專區](docs/screenshots/card-boxes.png) |
| **商品詳情** | **會員登入** |
| ![商品詳情](docs/screenshots/product-detail.png) | ![會員登入](docs/screenshots/login.png) |

---

## 系統架構與流程設計（Architecture & Workflows）

### 系統與資安加固架構

![NBA 卡包商城資安加固架構](docs/diagrams/system-architecture.svg)

### 登入認證、後台 CSRF 防護與購物流程

![cardboxShop 登入認證、後台 CSRF 防護與購物流程](docs/diagrams/core-workflow.svg)

---

## 資安防護設計（Security Controls）

| 防護層面 | 實作機制與邊界 | 對應模組／檔案 |
|---|---|---|
| **高強度密碼雜湊** | 註冊與修改密碼採用加鹽 PBKDF2-HMAC-SHA256（600,000 次迭代），登入只接受有效雜湊並停用舊明文帳號 | [`member_password.jspf`](src/main/webapp/WEB-INF/member_password.jspf)、[`disable_legacy_passwords.sql`](src/main/sql/disable_legacy_passwords.sql) |
| **Session 與導向防護** | 登入後重發 Session ID、設定 `HttpOnly`，並限制登入後僅能轉向指定商城白名單頁面 | [`web.xml`](src/main/webapp/WEB-INF/web.xml) |
| **同源與後台 CSRF Token** | 前台寫入請求檢查同源 POST；後台管理操作強制核對管理員角色與工作階段專用 CSRF Token | [`require_admin_csrf.jspf`](src/main/webapp/WEB-INF/require_admin_csrf.jspf)、[`admin_product_status_update.jsp`](src/main/webapp/admin/admin_product_status_update.jsp) |
| **舊路徑與維護頁封鎖** | 移除動態 JSP include 與自訂 JS/CSS 舊模板；透過 `web.xml` 封鎖資料匯入／清理／批次更新維護頁；訂單僅限管理員查詢 | [`web.xml`](src/main/webapp/WEB-INF/web.xml) |

---

## 快速開始（Quick Start）

需要 Java、Apache Tomcat 9（支援 `javax.servlet`）、MySQL、MySQL Connector/J，以及 Apache Commons FileUpload 1.6.0 與 Commons IO 2.19.0（放入 `WEB-INF/lib`）。

1. 於專用本機 MySQL 測試環境匯入 [`src/main/sql/nba_database_final.sql`](src/main/sql/nba_database_final.sql) 建立 `nba_db`。
2. 在 Tomcat 啟動環境設定環境變數：
   - `NBA_DB_URL`：`jdbc:mysql://localhost:3306/nba_db?useUnicode=true&characterEncoding=UTF-8&serverTimezone=Asia/Taipei`
   - `NBA_DB_USER` / `NBA_DB_PASSWORD`：本機 MySQL 帳號與密碼
3. 將 `src/main/webapp/` 部署至 Tomcat 應用程式目錄，開啟 `index.jsp` 並註冊測試會員即可使用。
