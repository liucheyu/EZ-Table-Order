# Architeckture Overview

## 系統邊界

```mermaid
flowchart LR
    subgraph client端
        Guest["客人手機<br/>瀏覽器"]
        Owner["店家手機<br/>瀏覽器"]
        Kitchen["廚房平板<br/>瀏覽器"]
    end

    subgraph server端
        API["API"]
        Push["消息推送"]
        DB("資料庫")
    end

    Pay["訂閱金流"]

    Guest --> |掃碼、點餐|API
    Owner --> |菜單、桌號、報表|API
    API --> DB
    API --> Push
    Push --> | 新訂單 | Kitchen
    API <--> | 訂閱服務 | Pay
```

## 主要元件和職責

|元件|職責|技術
|---|---|---|
|點餐網頁|掃碼、點餐、送單|TBD|
|店家後台|菜單、桌號、訂單、報表|TBD|
|API Server|處理請求|TBD|
|DB|資料儲存|TBD|
|消息推送|訂單推送到廚房|TBD|


## 核心資料流

訂單從掃碼到廚房收到訂單的資料流
```mermaid
sequenceDiagram
    actor 客人
    participant WEB as 點餐網頁
    participant API as API
    participant DB as 資料庫
    participant K as 廚房

    客人->>WEB: QR Code掃碼
    WEB->>API: 取得菜單（帶有桌號）
    API->>WEB: 回應菜單（為開桌則發Error）
    客人->>WEB: 選擇餐點並加入購物車
    WEB->>API: 建立購物車（帶冪等鍵）
    API-->>WEB: 回應當前購物車
    WEB->>API: 送出訂單（帶冪等鍵）、清除購物車
    API->>DB: 清除購物車、寫入訂單
    API-)K:通送訊息
    Note over K: 斷線時，重新拉取漏掉的訂單

```

## 未決的議題
| 議題 | 狀態 | 追蹤 |
|---|---|---|
|前後端技術線|評估中||
|店家登入方式|評估中||
|多語系處理|評估中||
