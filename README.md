# GraphAtlas

> 知識圖譜資料目錄管理平台 | Data Catalog & Graph Lineage

**狀態：MVP 規劃（尚未實作）**

GraphAtlas 是以 Neo4j 為目的端的資料目錄與資料血緣管理平台。以專案為管理單位，整合來源資料、Stage DB、ETL 與 Graph Schema，讓資料工程師能快速掌握資料規格、更新頻率、入圖對應及上下游相依性。

## 1. 設計目標

- 頁面職責明確：各頁面具備單一主要用途。
- 易於維護：透過 UI 表單、DDL 匯入與批次配置管理 Metadata。
- 一次維護、多處引用：避免各頁面重複填寫相同資訊。
- 自動產生資料血緣與 Graph Schema，不需手動畫圖。
- 不強制連線 MSSQL、Airflow 或 Neo4j；MVP 可離線維護 Metadata。
- 僅管理資料規格與對應關係，不存放原始業務資料。

## 2. 整體架構

```mermaid
flowchart LR
    S["Source Data<br/>MSSQL / FTP / Files"] --> E1["ETL / Replication"]
    E1 --> ST["Stage DB<br/>MSSQL"]
    ST --> E2["Graph ETL<br/>Airflow"]
    E2 --> G["Neo4j<br/>Node / Relationship"]
```

上述為邏輯血緣，實際來源、處理流程及目的端均由 Metadata 配置決定；同一 ETL 可對應多個來源與目的端。

## 3. 五個主要頁面

| 頁面 | 主要職責 | 呈現內容 |
|---|---|---|
| Project Overview | 專案總覽 | 資料來源數、資料表數、ETL 數、Node Label 數、Relationship Type 數、待補齊規格 |
| Data Catalog | 來源與中繼資料表管理 | DDL、欄位、資料型態、長度、主鍵、資料用途、更新政策、Housekeeping |
| ETL Catalog | ETL 規格及排程管理 | DAG ID、來源、目的端、執行頻率、更新方式、程式碼位置、負責人、相依性 |
| Graph Catalog | Neo4j Schema 管理 | Node Label、Relationship Type、Property、識別鍵、起點與終點、來源表及 Mapping |
| Data Lineage | 上下游資料流向 | Source → Stage → ETL → Neo4j；支援正向與反向追蹤 |

### 3.1 UI Wireframe

以下皆為示意資料，非實際系統或執行狀態。

```text
┌──────────────────────────────────────────────────────────────────┐
│ GraphAtlas                              Project: Demo Project   │
├────────────────┬─────────────────────────────────────────────────┤
│ 專案總覽       │ Project Overview                                │
│ 資料目錄       │ [Sources: 3] [Tables: 56] [ETL: 18]             │
│ ETL 管理       │ [Node Labels: 12] [Rel Types: 25] [待補規格: 4] │
│ 圖譜目錄       │                                                 │
│ 資料血緣       │ 資料來源分布           最近 Metadata 異動       │
│                │                                                 │
└────────────────┴─────────────────────────────────────────────────┘
```

#### Data Catalog

- 列表支援專案、來源、環境、關鍵字篩選。
- 點選 Table 進入詳細頁面，直接跳轉相關 ETL、Graph Mapping 及 Data Lineage。
- Source Table 與 Stage Table 由同一目錄管理，透過資料層級區分。

| 來源 | Table | 更新頻率 | ETL | Graph Mapping |
|---|---|---|---|---|
| Source A | COMPANY_INFO | 每日 | company_import | Organization |
| Source B | ACCOUNT_INFO | 每日 | account_import | BankAccount |
| File Source | SUPPLIER_LIST | 每月 | supplier_import | SUPPLIES |

資料表詳細頁面：Overview / Columns / Update Policy / ETL / Graph Mapping / Housekeeping。

#### ETL Catalog

- ETL 名稱、Airflow DAG ID（或其他排程識別碼）、程式碼位置、負責人。
- 來源資料表與目的端資產、執行頻率、排程時區、更新方式、上下游依賴。
- 區分 Source Update、Stage Update、Graph Update 三種更新政策。
- MVP 僅呈現配置資訊；實際執行時間及狀態需由未來的整合功能取得。

#### Graph Catalog

Node / Relationship 雙檢視，提供 Schema 圖與 Property Mapping。

```mermaid
flowchart LR
    O(("Organization")) -->|HAS_ACCOUNT| A(("BankAccount"))
    O -->|HAS_REPORT| F(("FinancialReport"))
    A -->|TRANSFER_TO| B(("BankAccount"))
```

| Source Column | Neo4j Property | Type |
|---|---|---|
| COMPANY_ID | tax_id | String |
| COMPANY_NAME | name | String |
| UPDATE_DATE | updated_at | Date |

Relationship Mapping 需另外定義 Relationship Type、方向、起點與終點 Label，以及端點識別欄位和匹配規則。

#### Data Lineage

```mermaid
flowchart LR
    A["Source A.COMPANY_INFO"] --> B["Stage.COMPANY_INFO"]
    B --> C["company_import"]
    C --> D["Neo4j: Organization"]
```

可從任一資料表、ETL 或 Graph Entity 反向追蹤來源或正向查詢影響範圍。圖形由 Metadata 關係自動產生，支援多對多對應。

## 4. 資料維護流程

新增資料表採用四步驟表單，允許先儲存未完成配置，再逐步補齊。

1. **基本資訊**：專案、來源、DB、Schema、Table、資料用途、負責人、更新政策。
2. **DDL**：貼上或上傳 MSSQL DDL，自動解析欄位、型態、長度、NULL、主鍵；預覽後確認，未支援語法需明確提示。
3. **ETL**：選擇既有 ETL 或新增配置，設定來源、目的端、排程與更新方式。
4. **圖譜對應**：選擇既有 Node / Relationship，配置 Property、端點與來源欄位。

補充維護功能：

- Housekeeping：保留期限、清理依據、清理頻率、歸檔需求、負責人。
- 批次匯入多張表的 DDL，避免逐欄填寫。
- DDL 更新時顯示差異，避免直接覆蓋既有 Mapping。
- YAML / JSON 匯入與匯出，便於備份與移轉；不要求使用者手寫配置。
- 異動紀錄：修改人、時間、對象及異動內容。

## 5. Metadata 概念模型

```mermaid
erDiagram
    PROJECT ||--o{ DATA_SOURCE : contains
    PROJECT ||--o{ ETL_PIPELINE : contains
    PROJECT ||--o{ GRAPH_ENTITY : defines
    DATA_SOURCE ||--o{ DATA_TABLE : contains
    DATA_TABLE ||--o{ COLUMN : defines
    ETL_PIPELINE ||--o{ ETL_INPUT : reads
    DATA_TABLE ||--o{ ETL_INPUT : referenced_by
    ETL_PIPELINE ||--o{ ETL_TABLE_OUTPUT : writes
    DATA_TABLE ||--o{ ETL_TABLE_OUTPUT : referenced_by
    ETL_PIPELINE ||--o{ GRAPH_MAPPING : defines
    GRAPH_ENTITY ||--o{ GRAPH_MAPPING : targets
    GRAPH_ENTITY ||--o{ GRAPH_PROPERTY : defines
    GRAPH_MAPPING ||--o{ PROPERTY_MAPPING : contains
    GRAPH_PROPERTY ||--o{ PROPERTY_MAPPING : targets
    PROPERTY_MAPPING ||--o{ MAPPING_SOURCE : uses
    COLUMN ||--o{ MAPPING_SOURCE : referenced_by
```

七個核心實體：Project、Data Source、Data Table、Column、ETL Pipeline、Graph Entity、Graph Mapping。其餘為多對多關聯及 Property 管理的輔助實體。Relationship 起訖端點須另外引用 Node 定義；正式 ERD 與鍵值約束待開發時確認。

| 實體 | 主要資訊 |
|---|---|
| Project | 專案名稱、說明、負責人 |
| Data Source | 來源類型、邏輯 DB、環境 |
| Data Table | Schema、Table、DDL、用途、更新與保留政策 |
| Column | 欄位名稱、型態、長度、NULL、PK、說明 |
| ETL Pipeline | DAG ID、排程、程式位置、更新方式 |
| Graph Entity | Node Label 或 Relationship Type、識別鍵、端點定義 |
| Graph Mapping | ETL、目標圖譜實體、Property 對應、轉換規則 |

原則：同一份 Metadata 只維護一次；資料表更新頻率與 ETL 執行頻率各自管理，不混為一談。

## 6. 技術選型（提案）

| 層級 | 建議 |
|---|---|
| Frontend | Vue 3 + TypeScript |
| UI Framework | Element Plus |
| Backend | FastAPI |
| Metadata DB | SQLite（MVP；多使用者並行需求增加時再評估） |
| DDL Parser | SQLGlot，搭配 MSSQL DDL 相容性測試 |
| Data Lineage | Vue Flow |
| Graph Schema | Cytoscape.js |
| 匯入匯出 | YAML / JSON |

## 7. 開發範圍

### Phase 1 — MVP

- [ ] 專案、資料來源、Table、Column CRUD
- [ ] MSSQL DDL 解析、預覽、批次匯入
- [ ] 更新頻率與 Housekeeping 資訊管理
- [ ] ETL Catalog（來源、目的端、排程、相依性）
- [ ] Node、Relationship、Property 及 Mapping 管理
- [ ] Table-level Data Lineage、Graph Schema 自動生成
- [ ] 五個主要頁面、搜尋、篩選及跨頁跳轉
- [ ] YAML / JSON 匯入匯出及異動紀錄

### Phase 2 — 後續擴充

- [ ] Column-level Data Lineage 視覺化
- [ ] Airflow API 自動同步及實際執行狀態
- [ ] Neo4j Schema 自動掃描及 Metadata 差異比對
- [ ] 資料品質監控與更新時效檢查

## 8. MVP 驗收條件

- 能建立多個專案並隔離各專案 Metadata。
- 能從 DDL 匯入資料表規格並補充欄位說明，不需連線來源 DB。
- 能設定一個 ETL 對應多個來源與目的端。
- 能完整定義 Node、Relationship 端點及 Property Mapping。
- 能從資料表追蹤至 Neo4j，亦能從圖譜實體反查來源表。
- 修改同一份 Metadata 後，各頁面與血緣圖一致更新。
- 能匯出、重新匯入 Metadata 並保留其關聯。
- 不將未配置資訊顯示為已驗證或即時執行結果。

## 9. 建議專案結構

```text
GraphAtlas/
├── frontend/       # Vue UI
├── backend/        # FastAPI、Metadata、DDL 解析
├── metadata/       # 示意配置與匯出格式
├── tests/          # 解析、Mapping、血緣與 API 測試
├── docs/           # 詳細設計文件
└── README.md
```

以上為規劃中的目錄，並非已建立的程式碼。

## 10. 安全與維運

- Repository 僅存放通用設計及虛構範例，不放入真實主機位址、帳密、內部業務資料或未經授權的 DDL。
- 實際部署須依環境要求確認存取權限、Metadata 敏感性及備份政策。
- Metadata 缺漏應明確標示待補，不推估或假造實際排程與資料狀態。
