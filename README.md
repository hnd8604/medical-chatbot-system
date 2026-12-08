# Medical Chatbot — hỏi đáp dữ liệu y tế bằng tiếng Việt trên FHIR

Webapp cho phép bệnh nhân, bác sĩ và admin tra cứu dữ liệu y tế bằng ngôn ngữ tự nhiên
("bệnh nhân BN2026-00001 đang dùng thuốc gì?", "huyết áp 3 tháng qua thế nào?",
"HbA1c nghĩa là gì?").

Hệ thống thiết kế quanh **FHIR**: LLM **không sinh SQL** và không truy vấn trực tiếp database
nội bộ của HAPI FHIR. Mọi dữ liệu y tế chỉ đi qua **tool gọi FHIR REST API**, và câu trả lời
chỉ được dùng dữ kiện mà tool trả về — không có dữ kiện thì chatbot nói không biết, không đoán.

> Khởi đầu là mini-project của chương trình **Viettel Digital Talent 2026**, sau đó được mở rộng
> thêm phần agent, kiểm soát chi phí LLM và quản trị.

## Những điểm đáng xem

### 1. Tool-use thay cho sinh truy vấn

LLM chỉ được chọn tool và điền tham số; `chatbot-service` mới là nơi gọi FHIR.

- 14 tool FHIR (`chatbot-service/tools/`): tìm/đọc bệnh nhân, Observation (kèm **trend** theo
  thời gian), Encounter, Condition, MedicationRequest, đọc cả nhóm bệnh nhân, giải thích mã y khoa.
- Plan nhiều bước có **validator** riêng (`agent/planning/validator.py`): chặn tool không tồn tại,
  tham số sai, vượt trần `MAX_PLAN_STEPS=4` → plan hỏng thì hỏi lại người dùng, không thực thi.
- **Grounding check** (`agent/answer/grounding.py`, mặc định `enforce`): câu trả lời phải truy được
  về evidence; con số/mốc thời gian không có trong evidence sẽ bị chặn trước khi trả về.

### 2. Agent có đường tắt để không đốt tiền LLM

Luồng trong `agent/graph.py` — mỗi nhánh thoát sớm là một LLM call tiết kiệm được:

```
prepare ─ triage ──(cấp cứu: nhận bằng luật)──────────────────────────> END   0 LLM call
             └─ cache_lookup ──(semantic cache hit)──────────────────-> END   0 LLM call
                      └─ route ─┬─ general_chat / conversation_meta ──> END   1 LLM call
                                ├─ unsupported / clarify ─────────────> END   0 LLM call
                                └─ plan ─ validate ─ execute ─ respond > END   2–3 LLM call
```

- **Triage cấp cứu** bằng luật (`nlp/emergency.py`): câu có dấu hiệu nguy cấp được trả lời ngay
  bằng hướng dẫn gọi cấp cứu, không chờ LLM.
- **Semantic cache** trên Qdrant (`cache/semantic_cache.py`): embedding đa ngữ MiniLM-L12,
  ngưỡng tương đồng `0.94`, TTL ngắn (300 s) vì nội dung có PHI.
- **Plan cache** riêng (`agent/planning/plan_cache.py`): chỉ lưu *hình dạng câu hỏi → plan*,
  không chứa PHI, nên TTL dài 24 h, ngưỡng `0.92`.
- **Router/planner bằng luật** (`rule_router.py`, `rule_planner.py`) làm nền: chạy được không cần
  LLM, dùng cho chế độ offline và làm mốc so sánh khi đo.

### 3. Kiểm soát chi phí và hạn mức

- **Quota theo người dùng** chặn ở Spring trước mỗi lượt chat (`QuotaService`, `QuotaPolicy`):
  giới hạn số request / token / chi phí mỗi ngày.
- **Model routing**: plan đơn giản → `MODEL_SIMPLE`, plan nhiều bước hoặc câu giải thích →
  `MODEL_COMPLEX`; dùng > 80 % quota (`QUOTA_DOWNGRADE_RATIO`) thì **luôn** hạ về model rẻ.
- **Low-cost mode** khi dùng > 90 % quota: siết evidence budget (12 000 → 6 000 ký tự),
  giãn tần suất tóm tắt hội thoại.
- **Rolling summary** (`agent/memory/summary.py`): chỉ gọi LLM tóm tắt khi session đủ dài
  (≥ 8 message), thay vì gửi lại cả lịch sử mỗi lượt.
- **LiteLLM gateway** là đường LLM duy nhất: quản lý key tập trung, trả cost từng call qua
  header `x-litellm-response-cost` → Spring ghi vào `LlmCallUsage` / `UsageLog` cho dashboard
  admin (theo người dùng, model, ngày). Gateway chạy không trạng thái (không DB, không spend log).
- **Lưới an toàn ở gateway**: trần chi tiêu toàn hệ thống 50 USD/ngày và `request_timeout=18s`
  (thấp hơn client 20 s, để không có call nào gateway còn tính tiền mà client đã bỏ). Chạm trần →
  429 → `chatbot-service` rơi về router/planner bằng luật và câu trả lời template.

### 4. Bảo mật và phạm vi dữ liệu

- JWT access/refresh, refresh token và token đã thu hồi lưu trong **Redis** (`RefreshTokenService`).
- RBAC 3 vai trò `USER` / `DOCTOR` / `ADMIN`; `USER` chỉ xem dữ liệu bệnh nhân đã liên kết với
  mình (`UserPatientLink`, `PatientScopeService`), và mặc định **không** được gọi tool đọc
  resource thô (`ALLOW_USER_RESOURCE_LOOKUP=false`).
- Rate limit cửa sổ cố định cho API và riêng cho `/auth` (`RateLimitInterceptor`,
  `AuthRateLimitInterceptor`), OTP đổi mật khẩu qua email.
- **Audit log** (`AuditLog`) cho hành động quản trị, **Alert** cho ngưỡng bất thường,
  backup/restore có lịch sử (`BackupHistory`, `RestoreHistory`).

### 5. Đo được, không chỉ "chạy được"

- `chatbot-service/tests/eval/run_eval.py`: bộ câu hỏi có nhãn (`expected_route`,
  `expected_tools`, `must_include`, `must_not_include`, `tags`), hỗ trợ hội thoại nhiều lượt.
  In độ chính xác route/tool/status, số LLM call, token, cost, latency p50/p95, tỉ lệ cache hit,
  và tách theo nhóm câu (time, trend, cohort, emergency, **injection**).
- So sánh trước–sau khi đổi prompt: `--json before.json` rồi `--baseline before.json`.
- `--offline`: chạy trong tiến trình với FHIR giả, router/planner bằng luật, **không gọi LLM**
  → không tốn tiền, dùng để kiểm nhãn eval còn khớp dữ liệu seed.
- Test: **237 test Python** (`pytest`) và **227 test Java** (`mvnw test`).

## Kiến trúc

```
                       ┌──────────────────────────────┐
  Browser ───────────► │ frontend  React + Vite :5174 │
                       └──────────────┬───────────────┘
                                      │ REST + SSE (JWT)
                       ┌──────────────▼────────────────────────────────┐
                       │ backend  Spring Boot :8081/api/v1             │
                       │ auth · RBAC · patient scope · quota & cost    │
                       │ session/chat history · audit · alert · backup │
                       └───┬──────────────────────────┬───────────────┘
                           │ PostgreSQL :5433         │ Redis (token, rate limit)
                           │                          │
                           │ POST /chat               ▼
                       ┌───▼──────────────────────────────────────────┐
                       │ chatbot-service  FastAPI + LangGraph :8000   │
                       │ triage · cache · route · plan · validate ·   │
                       │ execute · ground · answer                    │
                       └──┬────────────┬──────────────┬───────────────┘
                          │            │              │
             Qdrant :6333 │   LiteLLM  │ :4000        │ HAPI FHIR :8080/fhir
       semantic+plan cache│   gateway  │              │ (PostgreSQL :5434)
                          ▼            ▼              ▼
                                  OpenAI API    FHIR REST API
                                                      │
                                   LOINC · RxNorm · MedlinePlus (giải thích mã)
```

Spring giữ toàn bộ nghiệp vụ người dùng (auth, quyền, hạn mức, lịch sử); `chatbot-service`
chỉ nhận câu hỏi + ngữ cảnh đã được Spring xác thực và trả lời. Frontend không bao giờ gọi
`chatbot-service` hay HAPI FHIR trực tiếp.

## Công nghệ

| Thành phần | Công nghệ |
| --- | --- |
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, TanStack Query, React Router, Framer Motion |
| Backend | Java 21, Spring Boot, Spring Security (JWT resource server), Spring Data JPA, SSE |
| AI service | Python, FastAPI, LangGraph, Pydantic Settings |
| Dữ liệu | PostgreSQL (app + HAPI), Redis, Qdrant |
| Y tế | HAPI FHIR server, FHIR R4, LOINC, RxNorm, MedlinePlus |
| LLM | LiteLLM gateway, OpenAI API (`gpt-4o-mini` / `gpt-4.1-mini`) |
| Vận hành | Docker Compose, Maven Wrapper, `run-dev.sh` / `run-dev.ps1` |

## Chạy thử

Cần: Docker, JDK 21, Node.js 18+, Python 3 (có `python3-venv`), `curl`, `ss`, `setsid`.

```bash
# 1. Key cho LLM gateway (bỏ qua bước này thì stack vẫn chạy, chỉ không có LLM)
cp infra/litellm/.env.example infra/litellm/.env   # điền OPENAI_API_KEY
cp chatbot-service/.env.example chatbot-service/.env

# 2. Chạy cả stack: Docker infra → seed FHIR → chatbot-service → Spring → frontend
./run-dev.sh            # Windows: .\run-dev.ps1

# 3. Dừng (giữ volume Docker)
./run-dev.sh --stop
```

Script tự chờ HAPI FHIR sẵn sàng, **seed dữ liệu FHIR giả** nếu chưa có
(`infra/hapi-fhir/scripts/seed_fhir_data.py`), rồi kiểm tra một lượt chat thật từ đầu đến cuối
qua Spring. Cờ hữu ích: `--skip-install`, `--skip-seed`, `--skip-flow-check`, `--java-home <dir>`.

| Dịch vụ | Địa chỉ |
| --- | --- |
| Frontend | <http://localhost:5174> |
| Spring API | <http://localhost:8081/api/v1> |
| chatbot-service | <http://localhost:8000/health> |
| HAPI FHIR | <http://localhost:8080/fhir> |
| LiteLLM gateway | <http://localhost:4000> |
| App DB | `localhost:5433` · `medical_chatbot_app` / `app_user` / `app_password` |
| HAPI DB | `localhost:5434` · `hapi` / `admin` / `admin` |

Tài khoản demo (seed ở `backend/src/main/resources/db/devmigration/R__seed_demo_data.sql`):

| Tài khoản | Mật khẩu | Vai trò |
| --- | --- | --- |
| `user_demo` | `UserDemo123!` | USER — chỉ thấy bệnh nhân đã liên kết |
| `doctor_demo` | `DoctorDemo123!` | DOCTOR — tra cứu bệnh nhân, xem trend |
| `admin_demo` | `AdminDemo123!` | ADMIN — quota, chi phí, audit log, alert, backup |

Câu hỏi thử: `Bệnh nhân BN2026-00001 đang dùng thuốc gì?`

## Cấu trúc thư mục

```text
medical-chatbot-system/
├── backend/              # Spring Boot: auth, RBAC, quota/cost, chat session, admin
│   └── src/main/java/com/medicalchatbot/backend/
│       ├── controller/   # auth, chat, chat session, patient, usage, admin/*
│       ├── service/      # Quota, Cost, PatientScope, Audit, Alert, Backup, ChatTurn...
│       ├── security/     # JWT provider/converter, rate limit
│       └── entity/       # User, QuotaPolicy, UsageLog, LlmCallUsage, AuditLog...
├── chatbot-service/      # FastAPI + LangGraph
│   ├── agent/            # graph, nodes/, planning/, execution/, answer/, memory/
│   ├── tools/            # 14 tool FHIR + registry
│   ├── fhir/             # client + normalizer
│   ├── terminology/      # LOINC, RxNorm, MedlinePlus
│   ├── cache/            # semantic cache (Qdrant)
│   ├── nlp/              # emergency, time_range, patient_refs, value_filter...
│   └── tests/            # unit test + tests/eval (bộ đo)
├── frontend/             # React + TypeScript + Vite
├── infra/                # docker-compose: hapi-fhir, app-postgres, redis, qdrant, litellm
└── docs/                 # đề cương dự án
```

## Test và đo

```bash
# chatbot-service
cd chatbot-service && pytest -q
python -m tests.eval.run_eval --offline --verbose      # không cần stack, không tốn tiền
python -m tests.eval.run_eval --json before.json       # gọi LLM thật → tốn tiền

# backend
cd backend && ./mvnw test
```

## Tài liệu

- [Đề cương dự án](docs/DE_CUONG_DU_AN_CHATBOT_Y_TE_FHIR.md)
- [Thiết kế agent](chatbot-service/docs/agent.md)
- [ERD database](backend/docs/m12-database-erd.md)
- [Liên kết bệnh nhân](backend/docs/patient-link.md)

## Giới hạn

Dữ liệu FHIR là **dữ liệu giả sinh tự động** để demo; hệ thống không dùng cho mục đích chẩn đoán
hay điều trị. Câu trả lời luôn kèm nguồn dữ kiện và chatbot từ chối khi dữ liệu không có đáp án.
