# Architecture Overview

- 版本：v0.1
- 狀態：Draft
- 說明：標示 `TBD（#編號）` 的地方表示技術尚未決定，由對應的 decision Issue 追蹤；ADR 定案後替換為實際技術與 ADR 編號。

## 系統邊界

```mermaid
flowchart LR
    subgraph client["Client 端（皆為瀏覽器）"]
        Guest["客人手機<br/>點餐網頁"]
        Owner["店家手機<br/>店家後台"]
        Kitchen["廚房平板<br/>接單畫面"]
    end

    subgraph server["Server 端（雲端 TBD #8）"]
        API["API Server<br/>TBD #5"]
        Auth["店家認證<br/>TBD #17"]
        Push["訊息推送<br/>TBD #7"]
        DB[("資料庫<br/>TBD #6")]
    end

    Pay["訂閱金流<br/>TBD #9"]

    Guest -->|"掃碼、點餐（免登入）"| API
    Owner -->|"登入、菜單、桌號、報表"| API
    Kitchen -->|"登入、補拉訂單"| API
    API --> Auth
    API --> DB
    API --> Push
    Push -->|"新訂單"| Kitchen
    API <-->|"訂閱扣款、通知"| Pay
```

## 主要元件和職責

| 元件 | 職責 | 技術 |
|---|---|---|
| 點餐網頁 | 掃碼、瀏覽菜單、購物車、送單 | TBD（#5） |
| 店家後台 | 菜單、桌號與 QR Code、開關桌、結帳、報表 | TBD（#5） |
| 廚房接單畫面 | 即時顯示新訂單、斷線後補拉訂單 | TBD（#5、#7） |
| API Server | 處理請求、訂單合併、冪等檢查、多租戶隔離 | TBD（#5、#8） |
| 店家認證 | 店家與廚房平板登入 | TBD（#17） |
| 訊息推送 | 把新訂單推送到廚房平板 | TBD（#7） |
| 資料庫 | 店家、菜單、桌、訂單、帳務資料 | TBD（#6） |
| 訂閱金流 | 店家訂閱的定期扣款（外部服務） | TBD（#9） |
| 多語系 | 介面與菜單的繁中／英文 | TBD（#18） |

## 核心資料流

訂單從客人掃碼到廚房收到訂單的資料流：

```mermaid
sequenceDiagram
    actor 客人
    participant WEB as 點餐網頁
    participant API as API Server
    participant DB as 資料庫
    participant K as 廚房平板

    客人->>WEB: 掃 QR Code
    WEB->>API: 取得菜單（帶桌號 token）
    API-->>WEB: 回應菜單（未開桌或 token 失效則回傳錯誤）
    客人->>WEB: 選擇餐點並加入購物車
    WEB->>API: 更新購物車
    API-->>WEB: 回應目前購物車
    客人->>WEB: 送出訂單
    WEB->>API: 送出訂單（帶冪等鍵）
    API->>DB: 檢查冪等鍵，已處理過則直接回傳原結果
    API->>DB: 寫入訂單（同桌已有主單則建立為加點）並清除購物車
    API-->>WEB: 回應送單成功
    API-)K: 推送新訂單
    Note over K: 斷線時，重新連線後向 API 補拉漏掉的訂單
```

## 未決議題

| 議題 | 狀態 | 追蹤 |
|---|---|---|
| 前後端技術棧 | 評估中 | #5 |
| 資料庫選擇與多租戶設計 | 評估中 | #6 |
| 即時推送方式 | 評估中 | #7 |
| 雲端平台與部署方式 | 評估中 | #8 |
| 訂閱金流服務 | 評估中 | #9 |
| 店家登入與認證方式 | 評估中 | #17 |
| 多語系處理方式 | 評估中 | #18 |
| 購物車存放位置（伺服器端或客人手機端） | 待 Design Doc 決定 | — |
| 桌號 token 設計（固定制、動態制的實作方式） | 待 Design Doc 決定 | — |
| 監控、備份與告警 | 待 #8 定案後評估 | — |
