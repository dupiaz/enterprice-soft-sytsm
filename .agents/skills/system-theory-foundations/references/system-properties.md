# System Properties & Classification — Deep Dive

## 1. Universal Properties of Systems (Thuộc tính Phổ quát)

Bộ thuộc tính áp dụng cho MỌI loại hệ thống — từ software, enterprise, đến sinh vật và xã hội.

### 1.1 Structural Properties (Thuộc tính Cấu trúc)

| Property | Định nghĩa | Software Example | Enterprise Example |
|:---|:---|:---|:---|
| **Boundary** | Phân biệt system với environment | API surface, network perimeter | Legal entity, market scope |
| **Components** | Thành phần cấu tạo | Services, modules, functions | Departments, teams, individuals |
| **Relationships** | Kết nối giữa components | API calls, events, shared data | Reporting lines, workflows, contracts |
| **Structure** | Tổ chức không gian/logic của components | Architecture topology | Org chart |
| **Hierarchy** | Phân cấp nhiều tầng | Class → Module → Service → System | Individual → Team → Dept → Division |

### 1.2 Behavioral Properties (Thuộc tính Hành vi)

| Property | Định nghĩa | Software Example | Enterprise Example |
|:---|:---|:---|:---|
| **Purpose** | Mục tiêu tồn tại | Serve user requests | Create customer value |
| **Behavior** | Cách hệ thống phản ứng với input | Request → Process → Response | Order → Fulfill → Deliver |
| **State** | Trạng thái tại thời điểm | Running, Degraded, Down | Growing, Stable, Declining |
| **Process** | Chuỗi hoạt động biến input → output | Build → Test → Deploy | Lead → Qualify → Close |

### 1.3 Dynamic Properties (Thuộc tính Động)

| Property | Định nghĩa | Software Example | Enterprise Example |
|:---|:---|:---|:---|
| **Emergence** | Tính chất mới ở cấp tổng thể | System-wide latency | Corporate culture |
| **Feedback** | Output ảnh hưởng ngược Input | Monitoring → Scaling | KPI → Strategy adjustment |
| **Adaptation** | Thay đổi cấu trúc để tồn tại | Auto-scaling, Feature flags | Pivot strategy, Restructuring |
| **Evolution** | Thay đổi dài hạn có hướng | Monolith → Microservices | Small biz → Corporation |
| **Entropy** | Xu hướng mất trật tự | Code rot, Tech debt | Knowledge loss, Process decay |
| **Negentropy** | Chống lại entropy | Refactoring, Documentation | Training, Process improvement |

---

## 2. Cách Phân loại Hệ thống

### 2.1 Theo Tương tác với Môi trường

```
  Isolated System ──→ Closed System ──→ Open System
  (Không trao đổi      (Trao đổi energy    (Trao đổi cả
   gì cả)               nhưng không         energy và
                         matter)             matter/info)
```

Hầu hết mọi hệ thống thực tế (kể cả software và enterprise) đều là **Open Systems**.

### 2.2 Theo Mức độ Phức tạp (Boulding's Hierarchy)

Kenneth Boulding (1956) đề xuất 9 cấp độ phức tạp tăng dần:

| Level | Tên | Mô tả | Ví dụ |
|:---|:---|:---|:---|
| 1 | Frameworks | Cấu trúc tĩnh | Database schema, Org chart |
| 2 | Clockworks | Hệ thống cơ học xác định | CRON job, Assembly line |
| 3 | Thermostat | Hệ thống điều khiển đơn giản | Auto-scaler, Thermostat |
| 4 | Cell | Hệ thống tự duy trì | Self-healing service, Self-sustaining team |
| 5 | Plant | Hệ thống phát triển có tổ chức | Growing codebase, Scaling startup |
| 6 | Animal | Hệ thống di động, có mục đích | Mobile agent, Sales team |
| 7 | Human | Hệ thống tự nhận thức | AI system, Reflective individual |
| 8 | Social | Hệ thống tổ chức xã hội | Software ecosystem, Corporation |
| 9 | Transcendental | Hệ thống vượt trên hiểu biết | Market dynamics, Global economy |

**Software systems** thường ở Level 3-5 (tùy mức tự chủ).
**Enterprise systems** thường ở Level 7-8 (do yếu tố con người).

### 2.3 Theo Bản chất Vấn đề: Hard vs Soft Systems

| Tiêu chí | Hard Systems | Soft Systems |
|:---|:---|:---|
| **Vấn đề** | Rõ ràng, có thể định nghĩa | Mơ hồ, nhiều cách hiểu |
| **Mục tiêu** | Đo lường được | Chủ quan, đa chiều |
| **Giải pháp** | Tối ưu, có thể tính toán | Không có "đáp án đúng duy nhất" |
| **Methodology** | Systems Engineering, OR | Soft Systems Methodology |
| **Ví dụ Software** | Optimize query performance | Choose right architecture for team |
| **Ví dụ Enterprise** | Minimize production cost | Build innovative culture |

### 2.4 Theo Hành vi: Simple, Complicated, Complex, Chaotic (Cynefin)

Dave Snowden's Cynefin Framework phân loại domains ra quyết định:

```
         ┌─────────────────┬─────────────────┐
         │   COMPLEX       │  COMPLICATED     │
         │                 │                  │
         │  Cause-effect   │  Cause-effect    │
         │  only seen in   │  discoverable    │
         │  retrospect     │  with analysis   │
         │                 │                  │
         │  Probe-Sense-   │  Sense-Analyze-  │
         │  Respond        │  Respond         │
         │                 │                  │
         │  ▶ Emergent     │  ▶ Good          │
         │    Practice     │    Practice      │
         ├─────────────────┼─────────────────┤
         │   CHAOTIC       │  CLEAR           │
         │                 │  (Simple/Obvious)│
         │  No cause-      │  Cause-effect    │
         │  effect          │  obvious         │
         │  detectable     │                  │
         │                 │  Sense-Categorize│
         │  Act-Sense-     │  -Respond        │
         │  Respond        │                  │
         │                 │  ▶ Best          │
         │  ▶ Novel        │    Practice      │
         │    Practice     │                  │
         └─────────────────┴─────────────────┘
```

**Software hệ thống** thường nằm ở Complicated → Complex.
**Enterprise hệ thống** gần như luôn nằm ở Complex (do yếu tố con người).

---

## 3. System Axioms (Bộ Tiên đề Hệ thống)

Dựa trên tổng hợp từ Bertalanffy, Ashby, Beer, Meadows, và Checkland, bộ tiên đề tối thiểu để định nghĩa một "Hệ thống":

### Axiom 1: Boundary Axiom
> Mọi hệ thống đều có ranh giới phân biệt nó với môi trường. Ranh giới có thể cứng (physical — server, tòa nhà) hoặc mềm (logical — API contract, legal entity).

### Axiom 2: Composition Axiom
> Mọi hệ thống đều bao gồm các thành phần (components/elements) có quan hệ với nhau. Nếu các thành phần không có quan hệ, đó là tập hợp (aggregate), không phải hệ thống.

### Axiom 3: Purpose Axiom
> Mọi hệ thống đều tồn tại vì MỘT mục đích (purpose) — dù mục đích đó có thể ngầm ẩn hoặc được diễn giải khác nhau bởi các stakeholders khác nhau.

### Axiom 4: Emergence Axiom
> Hệ thống sở hữu ít nhất MỘT thuộc tính mà không thành phần riêng lẻ nào có (emergent property). Nếu không có emergent property, đó chỉ là tập hợp.

### Axiom 5: Environment Axiom
> Mọi hệ thống (trừ "vũ trụ" nếu xem nó là hệ thống bao hàm tất cả) đều tồn tại trong một môi trường (environment/supersystem) và chịu ảnh hưởng bởi môi trường đó.

### Sử dụng Bộ Tiên đề

Khi phân tích bất kỳ thực thể nào, kiểm tra 5 axioms:

| Câu hỏi | Nếu "Không" |
|:---|:---|
| Có ranh giới rõ ràng không? | Cần xác định boundary trước |
| Các thành phần có quan hệ không? | Đó là tập hợp, không phải hệ thống |
| Có mục đích không? | Cần xác định purpose trước khi thiết kế |
| Có tính chất nổi lên không? | Có thể phân tích riêng lẻ, không cần systems thinking |
| Chịu ảnh hưởng môi trường không? | Có thể xem là closed system (rất hiếm) |
