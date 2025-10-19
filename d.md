# Architecture Decision Record: Solution 3 + Method B

## 文檔資訊

- **決策日期**: 2025-10-19
- **狀態**: 已決定 (Decided)
- **決策者**: Mason
- **影響範圍**: 整體系統架構、資料庫設計、API 設計

---

## 目錄

1. [需求背景](#需求背景)
2. [核心需求](#核心需求)
3. [架構決策](#架構決策)
4. [Solution 3 詳細說明](#solution-3-詳細說明)
5. [Method B 實作細節](#method-b-實作細節)
6. [完整 Schema 設計](#完整-schema-設計)
7. [實作指南](#實作指南)
8. [效能分析](#效能分析)
9. [成本分析](#成本分析)
10. [遷移策略](#遷移策略)
11. [風險與緩解措施](#風險與緩解措施)

---

## 需求背景

### 業務場景

本系統是一個**多租戶預約管理 SaaS 平台**，服務對象包括美業（美容美髮）、診所、教學等預約制行業。

### 雙重客戶模型

系統需要同時支援兩種完全不同的客戶類型：

#### 類型 1: 個人專業從業者
- **特徵**: 自由工作者、獨立接案
- **範例**: 自由美髮師、獨立美甲師、家教老師
- **需求**:
  - 個人訂閱（可單獨付費使用系統）
  - 管理個人客戶和預約
  - 建立和維護個人履歷/作品集
  - 可以受雇於組織，但保留個人資料主權

#### 類型 2: 組織經營者
- **特徵**: 單店、多店、連鎖集團
- **範例**:
  - 單店美容院（1 家店，3-5 名員工）
  - 多店沙龍（5-10 家分店）
  - 連鎖集團（50-100+ 家分店）
- **需求**:
  - 組織訂閱（按分店數或員工數計費）
  - 管理多個分店
  - 管理員工和權限
  - 查看跨店報表和統計
  - 員工績效管理

---

## 核心需求

### 1. 多分店權限管理

**場景**: 連鎖集團 owner 擁有 100 家分店，但希望：
- 店長 A 只能看到「台北忠孝店」的資料
- 店長 B 只能看到「高雄三多店」的資料
- 集團老闆可以看到所有分店資料
- 區域經理可以看到特定區域（例如北部所有分店）的資料

**必須支援**:
- ✅ 細粒度的權限控制（分店層級隔離）
- ✅ 彈性的權限分配（可動態調整員工可見範圍）
- ✅ 跨店報表查詢（集團老闆看整體業績）
- ✅ 資料安全隔離（防止資料洩漏）

### 2. 員工工作履歷保留

**場景**: 員工離職時，系統自動生成其在該組織的工作履歷作為未來求職證明。

**核心原則**:
- ✅ **履歷屬於員工個人**（不屬於組織）
- ✅ 組織只保留統計性績效快照（不含個人詳細履歷）
- ✅ 自動履歷生成（離職時觸發）
- ✅ 履歷驗證機制（前雇主可驗證真實性）

**資料主權分離**:

| 資料類型 | 擁有者 | 儲存位置 | 範例 |
|---------|-------|---------|------|
| 個人履歷 | 員工個人 | `professional_employment_history` | 工作期間、職位、服務數量、營收 |
| 組織績效快照 | 組織 | `organization_employee_performance` | 統計數據（總業績、客戶數、評分） |

### 3. 高效能查詢需求

**日常操作比例**:
- 90% 單店查詢（店長、員工看自己店的資料）
- 10% 跨店查詢（集團老闆看整體報表）

**效能目標**:
- 單店查詢: < 50ms
- 跨店報表: < 500ms
- 預約衝突檢測: < 100ms

### 4. 可擴展性需求

**預期成長**:
- 初期: 100-1,000 家分店
- 1 年後: 5,000 家分店
- 3 年後: 10,000+ 家分店

**必須支援**:
- ✅ 水平擴展（可針對大客戶提供獨立資料庫）
- ✅ 差異化定價（基礎版共用 DB、專業版獨立 DB）
- ✅ VIP 客戶隔離（避免大客戶影響小客戶效能）

### 5. 員工個人化服務定價

**場景**: 美髮沙龍中，不同資歷的設計師提供相同服務但價格不同。

**實際案例**:
- 資深設計師 A：修眉 $690、剪髮 $990、燙髮 $990
- 初級設計師 B：修眉 $490、剪髮 $690、燙髮 $790
- 每位員工可以有多個職業標籤（造型師、喇叭師等）

**核心原則**:
- ✅ **員工可以有多個職業**（例如：同時是造型師和美甲師）
- ✅ **服務價格由員工自訂**（不是分店統一價格）
- ✅ **服務按職業分類顯示**（方便客戶選擇）
- ✅ **員工可自訂服務時長和緩衝時間**

**資料模型**:

| 層級 | 表名 | 用途 | 範例 |
|------|------|------|------|
| 職業分類 | `professions` | 職業類別定義 | 造型師、美甲師、美容師 |
| 員工職業 | `employee_professions` | 員工具備的職業（多對多） | 員工 A 是造型師 + 美甲師 |
| 服務目錄 | `services` | 分店的服務項目模板 | 修眉、剪髮、燙髮 |
| 員工服務定價 | `employee_services` | 員工提供該服務的自訂價格 | 員工 A 的修眉 $690 |

### 6. 跨組織兼職員工與組織權限管理

**場景 1: Organization Owner 權限**

Happy Salon 集團老闆（Organization Owner）需要：
- ✅ **新增員工**：可以將新員工加入任何分店
- ✅ **刪除員工**：可以從任何分店移除員工
- ✅ **分配權限**：可以指定員工能看到哪些分店的資料
  - 例如：店長 A 可以看「台北忠孝店」和「台北東區店」
  - 例如：區域經理可以看北部所有分店

**場景 2: 跨組織兼職員工**

美髮師 Alice 的實際工作情況：
- 週一至週三：在 **Happy Salon 台北店**工作（Organization A）
- 週四至週五：在 **Beauty Pro 高雄店**兼職（Organization B）
- 週末：在自己的**獨立工作室**接案（Organization C）

**核心原則**:
- ✅ **單一登入帳號**：一個 email 對應一個系統帳號
- ✅ **多重身份**：一個用戶可以在多個 tenant 擔任員工
- ✅ **跨組織兼職**：這些 tenant 可以屬於不同的 Organization
- ✅ **身份切換**：登入後可以切換當前工作的分店
- ✅ **獨立權限**：每個身份有獨立的角色和權限

**架構挑戰**:

| 挑戰 | 說明 | 解決方案 |
|------|------|---------|
| 身份管理 | 一個人在不同分店有不同身份 | `system_users` (系統帳號) + `user_identities` (多重身份) |
| 權限隔離 | 不同身份有不同權限 | 每個 identity 獨立的 role 和 permissions |
| 資料隔離 | 切換身份時看到不同資料 | JWT token 包含 `current_identity_id` |
| 履歷整合 | 員工離職時整合所有工作經歷 | `professional_employment_history` 關聯所有身份 |

---

## 架構決策

### 最終決定：Solution 3 + Method B

#### Solution 3: Tenant = 分店（Store-Level Tenancy）

**核心概念**:
```
組織架構:
Organization (集團)
├── Tenant (分店 1) - tenant_id = 1
├── Tenant (分店 2) - tenant_id = 2
└── Tenant (分店 3) - tenant_id = 3

資料隔離:
- 每個分店是獨立的 tenant
- 預設所有分店共用同一個資料庫（database_strategy = 'shared'）
- 未來可針對 VIP 客戶提供獨立資料庫（database_strategy = 'isolated'）
```

#### Method B: 添加 organization_id 欄位

**解決跨店查詢效能問題**:
```sql
-- 所有業務表都包含兩個 ID
CREATE TABLE bookings (
    id BIGINT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
    tenant_id BIGINT UNSIGNED NOT NULL,           -- 分店 ID（主要隔離）
    organization_id BIGINT UNSIGNED NOT NULL,      -- 集團 ID（跨店查詢）
    -- ... 其他欄位
);

-- 跨店查詢超快
SELECT * FROM bookings
WHERE organization_id = 2  -- 一句話查所有分店
  AND date = '2025-10-19';
```

---

## Solution 3 詳細說明

### 架構圖

```
┌─────────────────────────────────────────────────────────────┐
│                    System Identity Layer                     │
│  (系統身份層：統一登入、多重身份管理)                            │
├─────────────────────────────────────────────────────────────┤
│  - system_users (系統帳號：單一登入 email/password)            │
│  - user_identities (用戶身份：一個人在不同分店的多個身份)       │
│  - identity_permissions (身份權限：每個身份的獨立權限)          │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                    Organization Layer                        │
│  (集團層：管理多個分店、跨店權限、跨店報表)                     │
├─────────────────────────────────────────────────────────────┤
│  - organizations (集團)                                       │
│  - organization_owners (組織擁有者：管理員工和權限)            │
│  - organization_customers (共享客戶池)                        │
│  - organization_employee_performance (員工績效快照)           │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                      Tenant Layer                            │
│  (分店層：每個分店獨立運作)                                     │
├─────────────────────────────────────────────────────────────┤
│  - tenants (分店)                                             │
│  - employees (員工：關聯到 user_identities)                   │
│  - customers (分店客戶)                                       │
│  - services (服務項目)                                        │
│  - bookings (預約記錄)                                        │
│  - ... (其他業務表)                                           │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                   Professional Layer                         │
│  (個人專業層：自由工作者、員工個人履歷)                          │
├─────────────────────────────────────────────────────────────┤
│  - professionals (個人帳號：可選，關聯到 system_users)         │
│  - professional_employment_history (工作履歷 - 員工擁有)      │
│  - professional_certifications (證照)                        │
│  - professional_portfolio (作品集)                           │
└─────────────────────────────────────────────────────────────┘
```

### 身份管理架構說明

**多重身份系統**（解決跨組織兼職問題）：

```
Alice (system_user_id = 100, email: alice@example.com)
├── Identity 1: Happy Salon 台北店 員工 (identity_id = 1001)
│   ├── tenant_id = 10 (Happy Salon 台北店)
│   ├── organization_id = 1 (Happy Salon 集團)
│   ├── role = "staff"
│   └── employee_id = 50
│
├── Identity 2: Beauty Pro 高雄店 店長 (identity_id = 1002)
│   ├── tenant_id = 25 (Beauty Pro 高雄店)
│   ├── organization_id = 2 (Beauty Pro 集團)
│   ├── role = "manager"
│   └── employee_id = 78
│
└── Identity 3: Alice Studio 老闆 (identity_id = 1003)
    ├── tenant_id = 99 (Alice Studio)
    ├── organization_id = 10 (Alice 獨立工作室)
    ├── role = "owner"
    └── employee_id = 120
```

**身份切換流程**：

1. Alice 登入系統 → 看到 3 個可用身份
2. 選擇「Happy Salon 台北店 員工」→ JWT token 包含 `identity_id = 1001`
3. 所有 API 請求使用該身份的權限
4. 切換到「Beauty Pro 高雄店 店長」→ 重新取得 JWT token (`identity_id = 1002`)
5. 權限自動切換，可以看到不同的資料

### 優勢分析

#### 1. 天然的資料隔離
- 每個分店有獨立的 `tenant_id`
- 單店查詢只需要 `WHERE tenant_id = ?`（超快）
- 未來可升級為真正的物理隔離（獨立資料庫）

#### 2. 極致的查詢效能
```sql
-- 單店查詢（90% 的操作）
SELECT * FROM bookings
WHERE tenant_id = 5           -- 只掃描該分店資料
  AND date = '2025-10-19';
-- 執行時間: ~5ms（100 倍於 Solution 1）
```

#### 3. 水平擴展能力
```
階段 1（初期）: 所有分店共用一個 MySQL
階段 2（成長）: 大客戶可選擇獨立資料庫
階段 3（成熟）: 按區域/國家分散資料庫

範例:
- 一般客戶 → 主資料庫（db-main.example.com）
- VIP 客戶  → 專屬資料庫（db-vip-happysalon.example.com）
- 海外客戶 → 區域資料庫（db-us.example.com）
```

#### 4. 商業模式彈性
```
定價策略:
- 基礎版: $50/月（共用資料庫）
- 專業版: $150/月（獨立資料庫 + 保證效能）
- 企業版: $500/月（獨立資料庫 + 專屬客服 + SLA）

成本結構:
- 共用 DB 成本: $0.05/分店/月
- 獨立 DB 成本: $50/客戶/月
- 利潤空間: 專業版每月利潤 $100
```

#### 5. 運維優勢
- **故障隔離**: VIP 客戶資料庫故障不影響其他客戶
- **快速還原**: 可針對單一客戶還原備份（30 分鐘 vs 8 小時）
- **資料遷移**: 可輕鬆將特定客戶遷移到其他伺服器
- **合規友善**: 醫療/金融客戶可要求獨立資料庫

---

---

## 員工服務定價模型

### 設計理念

傳統的預約系統通常假設「服務價格由店家統一訂定」，但在美業（美容美髮）等行業中，**不同技師提供相同服務的價格通常不同**，取決於：
- 技師資歷和技術水準
- 客戶評價和人氣
- 認證資格（例如：國際美髮認證）

因此，本系統採用**雙層服務架構**：

```
Layer 1: 服務目錄（Service Catalog）
├── 分店定義可提供的服務項目（例如：修眉、剪髮、燙髮）
├── 提供建議價格和時長（base_price_cents, base_duration_minutes）
└── 員工可參考但不強制使用

Layer 2: 員工服務定價（Employee Services）
├── 每位員工選擇自己要提供哪些服務
├── 自訂每個服務的價格（custom_price_cents）
├── 自訂每個服務的時長（custom_duration_minutes）
└── 自訂前後緩衝時間（buffer_before/after_minutes）
```

### 資料流程圖

```
┌─────────────────────────────────────────────────────────────┐
│  Step 1: 分店建立服務目錄                                     │
├─────────────────────────────────────────────────────────────┤
│  services 表                                                 │
│  ├── 修眉（建議價格 $600，建議時長 60分鐘）                   │
│  ├── 剪髮（建議價格 $800，建議時長 90分鐘）                   │
│  └── 燙髮（建議價格 $1200，建議時長 120分鐘）                 │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│  Step 2: 員工設定自己的職業                                  │
├─────────────────────────────────────────────────────────────┤
│  employee_professions 表                                     │
│  ├── 員工A → 造型師（主要）                                  │
│  ├── 員工A → 美甲師（次要）                                  │
│  └── 員工B → 造型師（主要）                                  │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│  Step 3: 員工選擇要提供的服務並自訂價格                       │
├─────────────────────────────────────────────────────────────┤
│  employee_services 表                                        │
│  ├── 員工A - 修眉：$690（自訂價格），60分鐘                  │
│  ├── 員工A - 剪髮：$990（自訂價格），90分鐘                  │
│  ├── 員工B - 修眉：$490（自訂價格），50分鐘                  │
│  └── 員工B - 燙髮：$790（自訂價格），100分鐘                 │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│  Step 4: 客戶預約時選擇員工和服務                            │
├─────────────────────────────────────────────────────────────┤
│  bookings 表                                                 │
│  ├── 客戶X 預約 員工A 的「修眉」→ 收費 $690                  │
│  └── 客戶Y 預約 員工B 的「修眉」→ 收費 $490                  │
└─────────────────────────────────────────────────────────────┘
```


---

## 成本分析

### 資料庫成本

| 階段 | 分店數量 | 資料庫架構 | 月費 | 備註 |
|------|---------|-----------|------|------|
| **初期** | < 1,000 | 1 個共用 MySQL (db.m5.xlarge) | $200 | 與 Solution 1 相同 |
| **成長** | 1,000-5,000 | 1 個主 DB + 5-10 個 VIP DB | $1,200 | 可向 VIP 客戶收費 $150/月 |
| **成熟** | 10,000+ | 1 個主 DB + 100 個分散 DB | $12,000 | VIP 服務營收 $40,000/月 |

### 商業模式

```
定價策略（每個分店）:
- 基礎版: $50/月（共用資料庫）
- 專業版: $150/月（獨立資料庫 + SLA 保證）
- 企業版: $500/月（獨立資料庫 + 專屬支援）

成本結構:
- 共用 DB 邊際成本: ~$0.05/分店
- 獨立 DB 成本: ~$50/分店
- 專業版利潤: $100/分店/月
```

---

## 遷移策略

### 方案 A: 增量遷移（推薦）

**時程**: 8 週

| 週次 | 任務 | 風險 |
|------|------|------|
| 1-2 | 建立 Organization Layer | 低 |
| 3 | 為所有表添加 organization_id | 中 |
| 4 | 更新後端程式碼 + GORM hooks | 中 |
| 5-6 | 建立 Professional Layer + 自動履歷 | 低 |
| 7-8 | 前端新增跨店報表頁面 | 低 |

**優勢**:
- ✅ 現有功能不受影響
- ✅ 可逐步測試
- ✅ 風險可控

### 方案 B: 完整重建（不推薦）

**時程**: 3-6 個月

**風險**:
- ❌ 長時間無法上線新功能
- ❌ 可能引入大量 bugs
- ❌ 前端需要大量改動

---

## 風險與緩解措施

### 風險 1: 資料一致性問題

**風險**: organization_id 與 tenant_id 不一致

**緩解措施**:
```go
// 1. GORM Hook 自動填充
func (b *Booking) BeforeCreate(tx *gorm.DB) error {
    // 自動查詢並填充 organization_id
}

// 2. 應用層約束
func UpdateTenant(updates map[string]interface{}) error {
    if _, exists := updates["organization_id"]; exists {
        return errors.New("cannot modify organization_id")
    }
}

// 3. 定期一致性檢查（cron job）
func CheckDataConsistency() {
    var inconsistent []Booking
    db.Raw(`
        SELECT b.* FROM bookings b
        JOIN tenants t ON t.id = b.tenant_id
        WHERE b.organization_id != t.organization_id
    `).Scan(&inconsistent)

    if len(inconsistent) > 0 {
        // 發送告警
        alertAdmin("發現資料不一致", inconsistent)
    }
}
```

### 風險 2: 查詢效能下降

**風險**: 額外的 organization_id 欄位增加 index 大小

**緩解措施**:
```sql
-- 1. 定期分析 slow queries
SET global slow_query_log = 'ON';
SET global long_query_time = 0.5;  -- 超過 500ms 記錄

-- 2. 使用 EXPLAIN 分析查詢計劃
EXPLAIN SELECT * FROM bookings
WHERE organization_id = 2 AND start_at BETWEEN '2025-10-01' AND '2025-10-31';

-- 3. 定期優化表
OPTIMIZE TABLE bookings;
ANALYZE TABLE bookings;
```

### 風險 3: 遷移過程中的 Downtime

**緩解措施**:
```bash
# 1. 使用 pt-online-schema-change（零停機 ALTER TABLE）
pt-online-schema-change \
  --alter "ADD COLUMN organization_id BIGINT UNSIGNED NOT NULL" \
  D=reservation_app,t=bookings \
  --execute

# 2. 分批更新資料（避免鎖表）
UPDATE bookings
SET organization_id = (SELECT organization_id FROM tenants WHERE id = bookings.tenant_id)
WHERE id BETWEEN 1 AND 100000;
-- 重複執行，每次 10 萬筆

# 3. Blue-Green Deployment
# 在新環境完成遷移後，一次性切換
```

---

## 總結

### 決策摘要

✅ **採用 Solution 3 + Method B**

**理由**:
1. **效能**: 單店查詢 10 倍快於 Solution 1
2. **擴展性**: 可水平擴展，支援 10,000+ 分店
3. **商業價值**: 可提供差異化定價（獨立 DB 作為增值服務）
4. **成本**: 初期成本與 Solution 1 相同，規模化後利潤更高
5. **資料主權**: 支援員工履歷個人擁有（符合 GDPR）

### 下一步行動

1. ✅ **第 1 週**: 創建 011_create_organization_layer.sql migration
2. ✅ **第 2 週**: 創建 012_modify_tenants_for_solution3.sql migration
3. ✅ **第 3 週**: 創建 013_add_organization_id_to_business_tables.sql migration
4. ⏳ **第 3-4 週**: 創建 015_employee_service_pricing.sql migration（員工服務定價）
   - 新增 `employee_professions` 表（員工職業多對多關聯）
   - 新增 `employee_services` 表（員工服務自訂價格）
   - 修改 `services` 表（改為服務目錄模板）
5. ⏳ **第 4 週**: 更新 GORM models 和 handlers
   - 新增 `Profession`, `EmployeeProfession`, `EmployeeService` models
   - 新增 `EmployeeServiceHandler`（員工服務管理 API）
   - 修改 `BookingHandler.CreateBooking`（從 employee_services 取價格）
6. ⏳ **第 5-6 週**: 實作 Professional Layer 和自動履歷生成
7. ⏳ **第 7-8 週**: 前端新增跨店報表頁面和員工服務管理頁面

### 成功指標

- [ ] 單店查詢 < 50ms
- [ ] 跨店報表 < 500ms
- [ ] 資料一致性 99.99%+
- [ ] 零停機遷移
- [ ] VIP 客戶滿意度 > 90%
- [ ] 員工可自訂服務價格（支援多職業、個人化定價）
- [ ] 預約建立時使用員工自訂價格

---

**最後更新**: 2025-10-19
**負責人**: Mason
**狀態**: Ready for Implementation
**新增需求**: 員工個人化服務定價模型（2025-10-19）
