# 🏛️ Enterprise System ↔ Software System: Nghiên cứu qua lăng kính System Theory

> **Mục tiêu**: Xây dựng bộ tri thức hệ thống cho phép hiểu bản chất gốc rễ của "Hệ thống", phân tích song song Enterprise System và Software System, rút ra các patterns có thể học hỏi lẫn nhau.

## 📖 Hướng dẫn Đọc

Tài liệu được tổ chức theo **4 tầng** (từ nền tảng → ứng dụng) và **4 pha vòng đời** (Describe → Build → Operate → Refactor). Bạn có thể đọc theo tầng (từ trên xuống) hoặc theo pha (từ trái qua phải).

```
                    ┌──────────┬──────────┬──────────┬──────────┐
                    │ DESCRIBE │  BUILD   │ OPERATE  │ REFACTOR │
  ┌─────────────────┼──────────┼──────────┼──────────┼──────────┤
  │ Tầng 0: Theory  │          System Theory Foundations         │
  ├─────────────────┼──────────┼──────────┼──────────┼──────────┤
  │ Tầng 1A: Enterp │ BMC,BPMN │ Org Dsgn │ KPI,Gov  │ Change M │
  ├─────────────────┼──────────┼──────────┼──────────┼──────────┤
  │ Tầng 1B: Softw  │ UseCase  │ Arch Pat │ Monitor  │ Refactor │
  ├─────────────────┼──────────┼──────────┼──────────┼──────────┤
  │ Tầng 2: CrossMap│          Isomorphism Map                  │
  ├─────────────────┼──────────┴──────────┴──────────┴──────────┤
  │ Tầng 3: Synthes │          System Genome                    │
  └─────────────────┴───────────────────────────────────────────┘
```

---

## 🗂️ Mục lục Tri thức

### Tầng 0 — Nền tảng Lý thuyết Hệ thống
| # | Chủ đề | File | Mô tả |
|---|--------|------|-------|
| 0.1 | System Theory Foundations | [SKILL.md](.agents/skills/system-theory-foundations/SKILL.md) | GST (Bertalanffy), Cybernetics (Ashby, Beer), System Dynamics (Meadows), Complex Adaptive Systems |

### Tầng 1 — Vòng đời Hệ thống (4 Pha)
| # | Pha | File | Nội dung chính |
|---|-----|------|---------------|
| 1.1 | ① Describe (Mô tả) | [SKILL.md](.agents/skills/lifecycle-describe/SKILL.md) | Methodologies mô tả hệ thống trước khi nó tồn tại |
| 1.2 | ② Build (Xây dựng) | [SKILL.md](.agents/skills/lifecycle-build/SKILL.md) | Methodologies hiện thực hóa hệ thống từ bản mô tả |
| 1.3 | ③ Operate (Vận hành) | [SKILL.md](.agents/skills/lifecycle-operate/SKILL.md) | Methodologies duy trì hệ thống hoạt động ổn định |
| 1.4 | ④ Refactor (Tái cấu trúc) | [SKILL.md](.agents/skills/lifecycle-refactor/SKILL.md) | Methodologies tiến hóa hệ thống sang trạng thái mới |

### Tầng 1A/1B — Phân tích Chuyên sâu theo Miền
| # | Chủ đề | File | Mô tả |
|---|--------|------|-------|
| 2.1 | Enterprise Architecture Patterns | [SKILL.md](.agents/skills/enterprise-arch-patterns/SKILL.md) | TOGAF, Zachman, Org Structures, Spotify Model |
| 2.2 | Software Architecture Patterns | [SKILL.md](.agents/skills/software-arch-patterns/SKILL.md) | Layered, Vertical Slice, Microservices, Hexagonal |
| 2.3 | Design Principles | [SKILL.md](.agents/skills/design-principles/SKILL.md) | SOLID, DRY, KISS và mapping sang Enterprise |
| 2.4 | Domain-Driven Design | [SKILL.md](.agents/skills/domain-driven-design/SKILL.md) | Bounded Context, Aggregate, Context Map |

### Tầng 2-3 — Tổng hợp & Ánh xạ
| # | Chủ đề | File | Mô tả |
|---|--------|------|-------|
| 3.1 | Bridge Theories | [SKILL.md](.agents/skills/bridge-theories/SKILL.md) | Conway's Law, Team Topologies, Wardley Mapping |
| 3.2 | Isomorphism Map | [SKILL.md](.agents/skills/isomorphism-map/SKILL.md) | Bảng đồng cấu 25+ cặp khái niệm |
| 3.3 | System Genome | [SKILL.md](.agents/skills/system-genome/SKILL.md) | Bộ gene chung, Decision Framework |

---

## 🔑 Quy ước Đọc

- **🔴 Critical**: Khái niệm cốt lõi, bắt buộc hiểu
- **🟡 High**: Quan trọng, nên đọc để có bức tranh đầy đủ
- **🟢 Medium**: Bổ sung, đọc khi cần đào sâu
- **↔**: Ký hiệu ánh xạ giữa Software và Enterprise
- **references/**: Thư mục chứa tài liệu deep-dive cho từng khái niệm

## 📚 Cách sử dụng

**Cho Con người**: Đọc từ README này → chọn chủ đề quan tâm → click vào link SKILL.md → đọc Quick Reference trước → đào sâu vào references/ nếu cần.

**Cho AI Agent**: Các file SKILL.md có YAML frontmatter với keywords trigger. Agent sẽ tự động scan `.agents/skills/` và load skill phù hợp khi gặp câu hỏi liên quan.
