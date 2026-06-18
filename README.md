# n8n 自動化與 AI Agent 作品集

本專案收錄使用 n8n 建立的工作流程自動化（Workflow Automation）與 AI Agent 應用，整合 Google Workspace、Gmail、Google Sheets、Google Calendar、LINE Messaging API 及 Google Gemini 等服務，實現企業常見流程自動化。

---

# 技術架構

* n8n Workflow Automation
* Google Gemini AI
* LINE Messaging API
* Gmail API
* Google Sheets API
* Google Calendar API
* Webhook
* HTTP Request
* Python Data Processing

---

# 專案列表

## 1. LINE AI 聊天機器人（Gemini AI Agent）

### 功能說明

使用 LINE Messaging API 與 Google Gemini 建立 AI 聊天助理。

使用者透過 LINE 傳送訊息後：

1. 接收 LINE 訊息
2. 傳送至 Gemini 模型
3. AI 產生回覆
4. 自動回傳至 LINE

### 使用技術

* n8n
* Gemini API
* LINE Messaging API
* AI Agent
* Memory Buffer

### 專案特色

* AI 對話系統
* 上下文記憶功能
* 即時訊息回覆

---

## 2. 課程報名系統

### 功能說明

建立線上課程報名表單。

使用者送出資料後：

1. 自動寫入 Google Sheets
2. 判斷報名課程
3. 發送對應課程通知信
4. 完成報名流程

### 使用技術

* n8n Form Trigger
* Google Sheets
* Gmail
* Workflow Routing

### 專案特色

* 零程式碼報名系統
* 自動化通知流程
* 資料集中管理

---

## 3. 會議室預約系統

### 功能說明

建立會議室租借申請平台。

系統自動：

1. 接收預約申請
2. 檢查 Google Calendar 時段
3. 建立會議行程
4. 寄送成功或失敗通知

### 使用技術

* Google Calendar
* Gmail
* n8n Form

### 專案特色

* 行程衝突檢查
* 自動建立行事曆事件
* Email 通知

---

## 4. 天氣預報 Email 自動通知

### 功能說明

每日定時取得中央氣象署天氣資料並寄送 Email。

### 功能流程

Schedule Trigger
→ Weather API
→ Data Processing
→ Email Notification

### 使用技術

* HTTP Request
* Gmail
* Schedule Trigger

### 專案特色

* 定時排程
* API 串接
* 自動通知

---

## 5. 發票資料整理系統

### 功能說明

利用 Python 自動解析請款資料。

系統可自動：

* 擷取發票號碼
* 擷取金額資訊
* 清理資料格式
* 寫入 Google Sheets

### 使用技術

* Python
* Data Processing
* Google Sheets
* n8n Code Node

### 專案特色

* 自動資料清理
* 財務資料整理
* 降低人工輸入錯誤

---

# 學習成果

透過這些專案實作並熟悉：

* Workflow Automation
* AI Agent Development
* API Integration
* Google Workspace Automation
* Business Process Automation
* Data Processing
* Prompt Engineering

---

# 作者

GitHub：
https://github.com/asdert-789

持續學習 AI、AI Agent、Workflow Automation、Python 與企業流程自動化開發。
