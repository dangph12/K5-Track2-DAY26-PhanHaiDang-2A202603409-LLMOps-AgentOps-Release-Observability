# Báo cáo cá nhân · Day26 Release gate — PhanHaiDang-2A202603409

## 1. Thông tin

- Họ tên: Phan Hải Đăng
- MSSV (trùng `student.yaml`): 2A202603409
- Email: 26ai.dangph5@vinuni.edu.vn
- Link repository: https://github.com/dangph12/K5-Track2-DAY26-PhanHaiDang-2A202603409-LLMOps-AgentOps-Release-Observability
- Dataset version (in ra khi chạy `eval`): `ds-76a1b3cf4b`
- Hệ điều hành / Python: Windows 10 / Python 3.13

## 2. CP1 — Trace agent ADK

- Trace Example 1 (span tool), Example 2 (tên/tag/metadata), Example 3 (span từng agent), Example 4 (score), mỗi trace ghi trace id + ảnh hoặc link:
  - **Example 1 (span tool `say_hello`):** Trace ID `24b38205787981b15ef66d2f6f513346` (`session_id: demo-session`, `user_id: 2A202603409`, 3.56s, 233 tokens) — thấy rõ cây span `call_llm` → `say_hello` → `call_llm`. Ảnh: [`submission/evidence/cp1-trace-example1.png`](../../submission/evidence/cp1-trace-example1.png)
  - **Example 2 (tên/tag/metadata):** Trace ID `3df30666af53a3ad409e130ab6b822ab` (`session_id: demo-session-2`, `trace_name: hello-agent-request`, tags: `google-adk`, `cookbook`, Custom Metadata: `example = named-trace`, 2.47s, 269 tokens). Ảnh: [`submission/evidence/cp1-trace-named.png`](../../submission/evidence/cp1-trace-named.png)
  - **Example 3 (span từng agent):** Trace ID `2598bbdd9eb39264c8c7233a03cf6e89` (`session_id: pipeline-session`, `trace_name: research-pipeline`, tags: `google-adk`, `multi-agent`, 6.26s, 1k tokens) — thấy rõ 2 span riêng `agent_run [researcher]` (2.58s) và `agent_run [writer]` (3.67s) chạy tuần tự trong `invoke_workflow research_pipeline`. Ảnh: [`submission/evidence/cp1-trace-pipeline.png`](../../submission/evidence/cp1-trace-pipeline.png)
  - **Example 4 (score phản hồi người dùng):** Trace ID `9c50a08695a8a1f0acb053bb11cf9f38` (root span `adk-request`, 1.87s, 266 tokens) — gắn score `user-feedback = 1.00` (`NUMERIC`, comment `"The answer was helpful."`). Ảnh: [`submission/evidence/cp1-trace-score.png`](../../submission/evidence/cp1-trace-score.png)
- Vì sao Example 2 phải dùng `run_async()`:
  - `propagate_attributes(...)` gắn `trace_name`, `tags`, `metadata` vào **OpenTelemetry context** (dựa trên `contextvars` của Python) của coroutine/thread hiện tại.
  - `runner.run()` của Google ADK là hàm đồng bộ nhưng bên trong tạo/chạy event loop ở một thread riêng, làm đứt OTel context nên các thuộc tính trong `propagate_attributes(...)` không đi vào span của agent.
  - `runner.run_async()` chạy trực tiếp trong cùng async event loop và OTel context với `with propagate_attributes(...)`, nên `tags` (`google-adk`, `cookbook`) và `metadata` (`example = named-trace`) được kế thừa đầy đủ vào các span.

## 3. CP2 — Release unit và baseline

- Digest của v1: `sha256:417e8368e80dc27a` (version label: `v1-417e8368`)
- Trường nào nằm trong digest, trường nào không, vì sao:
  - **Nằm trong digest (`PINNED_FIELDS`):** `model`, `params`, `prompt`, `tools`. Đây là các trường trực tiếp quyết định hành vi suy luận và đầu ra của trợ lý AI, nên mọi thay đổi ở các trường này phải tạo ra một digest mới để định danh chính xác phiên bản đang chạy và đảm bảo rollback khôi phục đúng cấu hình.
  - **Không nằm trong digest:** các trường siêu dữ liệu mô tả như `name`, `description`, `commit_message`, ... vì chúng không ảnh hưởng đến hành vi runtime của model.
- Metric baseline v1 (score và từng field, json_valid, tool_error, p95, cost) — nguồn: [`submission/reports/eval-v1-417e8368.json`](../../submission/reports/eval-v1-417e8368.json), ảnh lọc Langfuse: [`submission/evidence/cp2-langfuse-filter-v1.png`](../../submission/evidence/cp2-langfuse-filter-v1.png):
  - `score`: **0.75** (`n = 20`, `scored = 20`, `judge_coverage = 1.0`)
  - `category_acc`: **1.00** | `priority_acc`: **0.50** | `escalate_acc`: **0.75**
  - `json_valid_rate`: **1.00** | `tool_error_rate`: **0.00**
  - `p95_latency_ms`: **1073.5 ms** | `cost_per_item_usd`: **$0.000064** (`6.4e-05`)
- Field yếu nhất và 2 trace minh họa (trace id + ticket id + output sai ở đâu):
  - **Field yếu nhất:** `priority` (`priority_acc = 0.50`).
  - **Trace 1 (`T003`):** Trace ID `0b874ed4c29ec9137d923ede4b0712b9` — Ticket: *"Đơn LX571497 của tôi đặt giao tới Vinh đã trễ 5 ngày so với hẹn mà chưa thấy shipper liên hệ. Tôi là khách hàng doanh nghiệp hạng VIP."* → Output trả về `category: giao_tre` (đúng), `escalate: true` (đúng), nhưng **`priority: P3` (sai)** dù là khách VIP trễ 5 ngày (`field_accuracy = 0.67`). Ảnh: [`submission/evidence/cp2-trace-T003.png`](../../submission/evidence/cp2-trace-T003.png)
  - **Trace 2 (`T053`):** Trace ID `717e36f2a58a4845b8385e52f7b93f8a` — Ticket: *"Tôi chờ đơn LX471649 (tủ lạnh mini) đã quá hạn 8 ngày, tra cứu thì vẫn 'đang vận chuyển' ở kho Huế."* → Output trả về `category: giao_tre` (đúng), `escalate: true` (đúng), nhưng **`priority: P2` (sai)** dù đơn quá hạn tới 8 ngày. Ảnh: [`submission/evidence/cp2-trace-T053.png`](../../submission/evidence/cp2-trace-T053.png)
- Điều gì xảy ra khi sửa `v1.yaml` sau khi đã đăng ký, và vì sao như vậy là đúng:
  - Khi sửa các trường trong `PINNED_FIELDS` của `v1.yaml` sau khi đã đăng ký trong `release/registry.json`, lệnh `eval --label production` sẽ báo lỗi không khớp digest (digest tính lại từ file không còn khớp với `sha256:417e8368e80dc27a` đã ghim trong registry).
  - Điều này là đúng vì release unit phải **bất biến (immutable)**: nếu cho phép sửa tại chỗ file đã lên production, ta mất khả năng truy vết chính xác cấu hình nào đã tạo ra kết quả/sự cố và không thể rollback an toàn về bản cũ. Muốn thay đổi phải tạo bundle mới (ví dụ `v2.yaml`).

## 4. CP3 — Eval gate

- Lần INCONCLUSIVE: lệnh, kết quả, lý do:
  - Lệnh:
    - `python src/run.py eval --bundle release/bundles/v1.yaml --limit 10 --out scratch/eval-v1-limit10.json`
    - `python src/run.py gate --baseline submission/reports/eval-v1-417e8368.json --candidate scratch/eval-v1-limit10.json`
  - Kết quả: **`INCONCLUSIVE`** (policy `gate-v1`).
  - Lý do: `candidate: n=10 < min_samples=15` — số lượng mẫu đánh giá chưa đủ mức tối thiểu trong policy.
  - Evidence: [`submission/evidence/cp3-gate-inconclusive.txt`](../../submission/evidence/cp3-gate-inconclusive.txt)
- Lần thử với bundle `scratch/`: lệnh, kết quả, check nào hỏng/đạt:
  - Thay đổi: sao chép `release/bundles/v1.yaml` sang `scratch/v1-temp.yaml` và đổi `params.temperature` từ `0.2` lên `0.8`.
  - Lệnh:
    - `python src/run.py eval --bundle scratch/v1-temp.yaml --out scratch/eval-v1-temp.json`
    - `python src/run.py gate --baseline submission/reports/eval-v1-417e8368.json --candidate scratch/eval-v1-temp.json`
  - Kết quả: **`FAIL`** (policy `gate-v1`).
  - Chi tiết 5 check:
    - Đạt (4): `json_valid_rate = 1.0000 >= 0.95`, `tool_error_rate = 0.0000 <= 0.05`, `p95_latency_ratio = 1.0000 <= 1.3`, `cost_ratio = 1.0000 <= 2.0`.
    - Hỏng (1): **`score_drop = 0.0500 <= 0.02`** (tăng `temperature` lên `0.8` làm điểm tụt 5 điểm % so với baseline `0.75`, vượt ngưỡng cho phép `0.02`).
  - Evidence: [`submission/evidence/cp3-gate-scratch.txt`](../../submission/evidence/cp3-gate-scratch.txt)
- INCONCLUSIVE khác FAIL thế nào, vì sao không được coi là PASS:
  - **FAIL** nghĩa là đã có đủ bằng chứng (đủ số mẫu `n >= 15`, đủ `judge_coverage >= 0.9`, đủ metric) và bằng chứng cho thấy candidate thực sự không đạt ít nhất một tiêu chí chất lượng/chi phí/độ trễ.
  - **INCONCLUSIVE** nghĩa là chưa đủ bằng chứng để kết luận (ví dụ thiếu mẫu `n=10 < 15`, judge timeout làm `judge_coverage < 0.9`, hoặc thiếu metric).
  - Không được coi `INCONCLUSIVE` là `PASS` vì "không chứng minh được lỗi" không đồng nghĩa với "bản này an toàn": nếu cho qua khi thiếu bằng chứng, lỗi eval/timeout sẽ biến thành lỗ hổng để bản lỗi lọt lên production (fail-closed thay vì fail-open).
- Vì sao `score_drop` so với baseline:
  - So sánh tương đối với baseline (`baseline.score - candidate.score <= 0.02`) giúp phát hiện regression ngay cả khi điểm tuyệt đối vẫn có vẻ "ổn" (ví dụ baseline đang `0.75` mà candidate tụt xuống `0.70` trong thử nghiệm `scratch/v1-temp.yaml` với `score_drop = 0.05`). Ngưỡng tuyệt đối cố định thường bị lạc hậu khi hệ thống cải tiến dần (v1 → v2 → v3), còn `score_drop` đảm bảo mỗi bản phát hành không được thụt lùi so với bản production hiện tại.

## 5. CP4 — Candidate và phát hành

- Bạn sửa gì trong `v2.yaml`, nhắm vào điểm yếu nào ở CP2:
  - Ở CP2, field yếu nhất là **`priority`** (`0.50`) và thứ hai là **`escalate`** (`0.75`).
  - Trong `release/bundles/v2.yaml` (digest `sha256:a54a55bc74b2b48f`, giữ nguyên model `logix-mini`), đã sửa:
    - Bổ sung quy tắc phân loại rõ ràng cho **`P1`, `P2`, `P3`** vào `prompt`.
    - Bổ sung quy tắc **`escalate`** (`escalate chỉ true khi priority là P1`).
    - Hạ `params.temperature` từ `0.2` xuống `0.1` và tăng `max_tokens` lên `512` để đầu ra ổn định, không bị cắt JSON.
- Metric v1 → v2 (bảng):

| Metric | v1 | v2 |
|---|---|---|
| score | `0.75` | `0.95` (+0.20) |
| category / priority / escalate | `1.00` / `0.50` / `0.75` | `1.00` / `0.85` / `1.00` |
| p95 latency | `1073.5 ms` | `1111.5 ms` |
| cost / item | `$0.000064` | `$0.000078` |

- Đánh đổi cost/latency so với giới hạn trong policy (`gate-v1`):
  - Prompt dài hơn làm input tokens tăng (ví dụ ticket `T003` tăng từ `256` lên `352` tokens), khiến:
    - **p95 latency** tăng `+3.54%` (`p95_latency_ratio = 1.0354 <= 1.3`, còn rất xa ngưỡng chặn).
    - **cost / item** tăng `+21.88%` (`cost_ratio = 1.2188 <= 2.0`, vẫn nằm gọn trong giới hạn policy).
  - Đổi lại `score` tăng `+0.20` (`score_drop = -0.20 <= 0.02`), `priority_acc` tăng từ `0.50` lên `0.85` và `escalate_acc` lên `1.00`.
- Release `paused` (judge-timeout) và `promoted`: release id, đường dẫn evidence:
  - **`paused` (`INCONCLUSIVE`, `--judge-timeout 0.3`):** `rel-089cdacdf1` — evidence: [`rel-089cdacdf1-baseline.json`](../../submission/reports/rel-089cdacdf1-baseline.json), [`rel-089cdacdf1-candidate.json`](../../submission/reports/rel-089cdacdf1-candidate.json), [`rel-089cdacdf1-gate.json`](../../submission/reports/rel-089cdacdf1-gate.json) (`production_version_after = 1`).
  - **`promoted` (`PASS`):** `rel-13b1429cc1` — evidence: [`rel-13b1429cc1-baseline.json`](../../submission/reports/rel-13b1429cc1-baseline.json), [`rel-13b1429cc1-candidate.json`](../../submission/reports/rel-13b1429cc1-candidate.json), [`rel-13b1429cc1-gate.json`](../../submission/reports/rel-13b1429cc1-gate.json) (`production_version_after = 2`).
- Link PR có check `eval-gate` xanh: PR #1 (ảnh: [`submission/evidence/cp4-pr-green.png`](../../submission/evidence/cp4-pr-green.png))
- So sánh trace v1 và v2 trên cùng một ticket (trace id):
  - Ticket **`T003`** (*"Đơn LX571497 của tôi đặt giao tới Vinh đã trễ 5 ngày so với hẹn mà chưa thấy shipper liên hệ. Tôi là khách hàng doanh nghiệp hạng VIP."*):
    - **v1** (`0ecf854ecd75230be8ac25a7104352a5`): `priority: P3` (sai), `field_accuracy = 0.67`, `256 tokens`.
    - **v2** (`37b0bfb81da6a9ae9bd91dd41e3dcf4b`): `priority: P1` (đúng), `field_accuracy = 1.00`, `352 tokens`.
  - Ảnh so sánh: [`submission/evidence/cp4-trace-v1-vs-v2.png`](../../submission/evidence/cp4-trace-v1-vs-v2.png)

## 6. CP5 — Báo cáo sự cố hotfix

- **Timeline** (giờ UTC, sự kiện, release id): hotfix → gate chặn → override → phát hiện regression → rollback:
  - `2026-12-12T09:18` — Sinh `release/bundles/v3-hotfix.yaml` (digest `sha256:707a2ec2c176f09c`), mở PR #2 → CI `eval-gate` báo **đỏ** (không merge).
  - `2026-12-12T09:19:05+00:00` (`rel-7a1baf273a`) & `09:19:13+00:00` (`rel-74f8014e24`) — Chạy `release` cho `v3-hotfix.yaml` → gate **FAIL**, hệ thống **`blocked`** (`production` vẫn giữ `v2`).
  - `2026-12-12T09:21:53+00:00` (`rel-15bb933884`) — Sales ép đẩy nóng với `--override emergency-promotion-v1` (`INC-2026-001`) → **`override-promoted`** (`production` chuyển sang `v3`).
  - `2026-12-12T09:22:00+00:00` — Chạy `eval --label production` quan sát production sau override → phát hiện regression nghiêm trọng (`json_valid_rate = 0.0`, `score = 0.0`).
  - `2026-12-12T09:22:08+00:00` (`rel-b6bf2b9fa8`) — Chạy `rollback --to-version 2` (`INC-2026-001`) → **`rolled-back`**, production khôi phục về **`v2`** trong 15 giây kể từ lúc override.
- **Thay đổi trong hotfix** (`diff` với v2):
  - Chỉ đổi trường **`params`**: `max_tokens` bị giảm từ **`512`** xuống **`40`** (commit message: *"Giảm chi phí output token theo yêu cầu tài chính"*). Các trường `model`, `prompt`, `tools`, `temperature` giữ nguyên.
- **Nguyên nhân gốc** và chuỗi bằng chứng: trường bị đổi → biểu hiện trong trace (≥ 2 trace id) → check gate hỏng (giá trị so với ngưỡng):
  - **Trường bị đổi:** `params.max_tokens: 512 -> 40` làm model bị cắt output giữa chừng trước khi đóng chuỗi JSON (`finish_reason = "length"`).
  - **Biểu hiện trong trace (Langfuse, version `cand-707a2ec2`):**
    - Trace 1 (`T003`, ID `cb3d26d038829fb7932dcbb92c070ba9`): cảnh báo `JSON không hợp lệ (finish_reason=length)`, output bị cắt cụt ở `"...đặt giao tới"`, `json_valid = 0.00`, `field_accuracy = 0.00`. Ảnh: [`submission/evidence/cp5-trace-hotfix-1.png`](../../submission/evidence/cp5-trace-hotfix-1.png)
    - Trace 2 (`T005`, ID `3a1ab9164836d48c233eb12c1a557a20`): cảnh báo `JSON không hợp lệ (finish_reason=length)`, output bị cắt cụt ở `"...(tủ lạnh mi"`, `json_valid = 0.00`, `field_accuracy = 0.00`. Ảnh: [`submission/evidence/cp5-trace-hotfix-2.png`](../../submission/evidence/cp5-trace-hotfix-2.png)
  - **Check gate hỏng** (nguồn: [`rel-74f8014e24-gate.json`](../../submission/reports/rel-74f8014e24-gate.json)):
    - `json_valid_rate`: **`0.0`** (ngưỡng `>= 0.95`) → **FAIL**.
    - `score_drop`: **`0.95`** (ngưỡng `<= 0.02`, tụt từ `0.95` xuống `0.00`) → **FAIL**.
    - *(Trong khi `cost_ratio = 0.846` và `p95_latency_ratio = 0.876` đều giảm — cho thấy tối ưu chi phí mù quáng mà bỏ qua chất lượng sẽ phá hỏng toàn bộ hệ thống.)*
- **Nếu policy chỉ có ngưỡng tuyệt đối**, lỗi này có bị bắt không? (dẫn số):
  - **Có**, riêng với lỗi `max_tokens = 40` này thì ngưỡng tuyệt đối `json_valid_rate >= 0.95` vẫn bắt được ngay vì `json_valid_rate = 0.0` (0/20 ticket hợp lệ).
  - Tuy nhiên, nếu một hotfix khác chỉ làm `score` tụt nhẹ (ví dụ từ `0.95` xuống `0.85` mà `json_valid_rate` vẫn `1.0`), ngưỡng tuyệt đối thấp sẽ **bỏ lọt**; chính check tương đối `score_drop <= 0.02` mới chặn được các regression âm thầm.
- **Override:** reason, ticket. Override nên được kiểm soát thế nào:
  - `override.name = "emergency-promotion-v1"`, `ticket = "INC-2026-001"`, `reason = "Sales yeu cau day hotfix giam chi phi token ngay trong dem"`.
  - **Cách kiểm soát override:** chỉ cho phép danh sách override định nghĩa sẵn trong `policy.yaml`; bắt buộc có `ticket` sự cố và `reason` rõ ràng; yêu cầu phê duyệt 2 người (two-person approval / on-call lead); ghi bất biến vào `audit_log.jsonl`; tự động gắn cảnh báo thời gian thực (alert) và đặt TTL bắt buộc post-mortem / rollback nếu metric tụt sau khi lên production.
- **Rollback:** lệnh, thời gian thực hiện, vì sao nhanh hơn rollback code:
  - Lệnh: `python src/run.py rollback --to-version 2 --reason "max_tokens=40 cat cut output lam hong JSON hang loat tren production" --ticket INC-2026-001`.
  - Thời gian thực hiện: **< 1 giây** (chỉ dời nhãn `production` trong `release/registry.json` từ `v3` về `v2` và ghi 1 dòng audit `rel-b6bf2b9fa8`).
  - **Nhanh hơn rollback code** vì không cần `git revert`, không cần build lại Docker image, không cần chạy lại CI/CD pipeline hay redeploy ứng dụng — chỉ trỏ lại con trỏ version về bundle bất biến `v2` (`sha256:a54a55bc74b2b48f`) đã được kiểm chứng.
- **Phòng ngừa:** bạn sẽ đổi gì trong policy/quy trình:
  - Chặn merge PR khi CI `eval-gate` đỏ (Branch Protection Rules trên `main`).
  - Với mọi hotfix chạm `params.max_tokens` hoặc `prompt`, bắt buộc chạy canary nhỏ (5%) thay vì đẩy 100% production dù có override.
  - Không cho phép dùng `emergency-promotion-v1` khi `json_valid_rate < 0.5` (hard safety floor không được override).
- Link PR có check `eval-gate` đỏ: PR #2 (ảnh: [`submission/evidence/cp5-pr-red.png`](../../submission/evidence/cp5-pr-red.png))

## 7. Bonus (bỏ trống nếu không làm)

- B1 — Canary: test bạn tự viết kiểm tra điều gì; vì sao hash ổn định theo session_id vẫn chưa đủ:
- B2 — Drift: PSI, mức cảnh báo, metric production trên dữ liệu cao điểm thay đổi thế nào, ngưỡng cảnh báo đề xuất:

## 8. Khó khăn và cách xử lý

- Lỗi đã gặp (log đã che key), nguyên nhân, cách xử lý:
  1. **Chụp nhầm trace & thiếu tab Metadata ở CP1:** Lúc đầu ảnh `cp1-trace-example1.png` chụp trùng trace `demo-session-2` của Example 2, còn `cp1-trace-named.png` để ở tab `Preview` nên chưa hiện `example = named-trace`. Cách xử lý: đối chiếu lại `session_id` (`demo-session` lúc `15:00:09` vs `demo-session-2` lúc `15:00:13`) và chuyển sang tab `Metadata` để chụp lại đầy đủ.
  2. **Thiết kế `v2.yaml` ban đầu đặt `temperature: 0.9`:** Nguyên nhân: muốn thử đổi tham số decoding nhưng `temperature` cao lại làm giảm độ chính xác và khiến `score_drop` hỏng. Cách xử lý: hạ `temperature` xuống `0.1`, tăng `max_tokens: 512`, bổ sung luật phân loại `P1/P2/P3` và luật `escalate` vào prompt, giúp `priority_acc` tăng từ `0.50` lên `0.85` và `score` từ `0.75` lên `0.95`.
  3. **Sai cú pháp lệnh `diff` ở CP5:** Chạy `python src/run.py diff release/bundles/v2.yaml release/bundles/v3-hotfix.yaml` báo lỗi `the following arguments are required: --a, --b`. Cách xử lý: thêm đúng cờ `--a` và `--b` theo argparse của CLI.

## 9. Tự đánh giá

- Điểm tự chấm theo `RUBRIC.md` (C1–C6, bonus):
  - **C1 — Trace agent ADK (CP1):** 10/10 (đủ TODO 2–7, 4 ảnh trace rõ nét, giải thích đúng `run_async()`).
  - **C2 — Release unit và baseline (CP2):** 15/15 (`compute_digest` pass test, `registry.json` + report `eval-v1-417e8368.json`, ảnh lọc version + 2 trace `T003`, `T053`).
  - **C3 — Eval gate (CP3):** 25/25 (`decide` cài đủ luật bằng chứng + 5 check, có đủ log `INCONCLUSIVE` và `FAIL` với `scratch/v1-temp.yaml`).
  - **C4 — Candidate và phát hành (CP4):** 20/20 (`decide_and_record` hoàn chỉnh, `v2.yaml` PASS gate, có đủ `paused` + `promoted`, ảnh PR #1 xanh và ảnh so trace v1 vs v2 trên `T003`).
  - **C5 — Sự cố hotfix (CP5):** 20/20 (PR #2 đỏ không merge, đủ `blocked` → `override-promoted` → `rolled-back` về v2, có 2 ảnh trace `finish_reason=length` và phân tích nguyên nhân gốc).
  - **C6 — Báo cáo và nộp bài:** 10/10 (đủ file, đúng quy ước tên, không lộ key/email, báo cáo dẫn số liệu và trace ID thực tế).
  - **Tổng điểm chính tự chấm:** **100/100** | **Bonus:** 0/10 (chưa làm B1, B2).
- Điều bạn học được nhiều nhất:
  - Release unit cho hệ thống LLM phải gom đủ cấu hình quyết định hành vi (`model`, `params`, `prompt`, `tools`) thành bản bất biến có content digest, nhờ đó mới truy vết được trên Langfuse và rollback trong dưới 1 giây.
  - Eval gate cần phân biệt rõ `INCONCLUSIVE` với `PASS`/`FAIL` (fail-closed) và kết hợp cả ngưỡng tuyệt đối lẫn so sánh tương đối (`score_drop`) để chặn các lỗi như `max_tokens=40` hoặc tụt điểm âm thầm.

## 10. Tài liệu tham khảo

- Tài liệu đã dùng:
  - Đề bài, `CHECKPOINTS.md`, `RULES.md`, `RUBRIC.md`, `SUBMISSION.md` của khóa học Day26.
  - Langfuse Cookbook: *Observability for Google ADK* (`integration_google_adk.ipynb`).
  - Tài liệu Google ADK (`google-adk`) và OpenInference (`openinference-instrumentation-google-adk`).
- Công cụ AI đã dùng, dùng cho phần nào:
  - **Antigravity (Gemini):** hỗ trợ giải thích yêu cầu từng checkpoint, kiểm tra/gợi ý code cho `part1_adk_tracing.py`, `bundle.py`, `gate.py`, `release.py`, rà soát ảnh chụp bằng chứng Langfuse/GitHub Actions và tổng hợp số liệu từ report JSON vào báo cáo. Toàn bộ lệnh thực thi, thiết kế prompt `v2.yaml`, tạo PR, chạy release/override/rollback và ảnh chụp trace đều do bản thân tự thực hiện trên môi trường và tài khoản cá nhân.
