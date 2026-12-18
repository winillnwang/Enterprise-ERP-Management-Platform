# Enterprise ERP Management Platform

企業級 ERP 進銷存管理系統，採用模組化單體架構
（Modular Monolith），整合採購、銷售及庫存管理流程。

## 專案目標

- 建立完整的企業進銷存業務流程。
- 確保資料完整性及交易一致性。
- 實作 REST API 與角色權限管理。
- 建立可測試、可維護及可部署的後端系統。

## 技術架構

- Python
- Django
- Django REST Framework
- PostgreSQL
- Pytest
- Docker（規劃中）
- GitHub Actions（規劃中）

## 系統架構

Modular Monolith Architecture

## 開發進度

- [x] Phase 0 — 需求分析與系統設計
- [x] Phase 1 — 專案環境與基礎架構建置

## Health Check API

```http
GET /api/health/
```

Response:

```json
{
    "status": "ok"
}
```

## 自動化測試

```bash
python -m pytest -v
```