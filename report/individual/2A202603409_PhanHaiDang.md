# Báo cáo cá nhân · Day26 Release gate — PhanHaiDang-2A202603409

## 1. Thông tin

- Họ tên: Phan Hải Đăng
- MSSV (trùng `student.yaml`): 2A202603409
- Email:
- Link repository:
- Dataset version (in ra khi chạy `eval`):
- Hệ điều hành / Python:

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

- Digest của v1:
- Trường nào nằm trong digest, trường nào không, vì sao:
- Metric baseline v1 (score và từng field, json_valid, tool_error, p95, cost):
- Field yếu nhất và 2 trace minh họa (trace id + ticket id + output sai ở đâu):
- Điều gì xảy ra khi sửa `v1.yaml` sau khi đã đăng ký, và vì sao như vậy là đúng:

## 4. CP3 — Eval gate

- Lần INCONCLUSIVE: lệnh, kết quả, lý do:
- Lần thử với bundle `scratch/`: lệnh, kết quả, check nào hỏng/đạt:
- INCONCLUSIVE khác FAIL thế nào, vì sao không được coi là PASS:
- Vì sao `score_drop` so với baseline:

## 5. CP4 — Candidate và phát hành

- Bạn sửa gì trong `v2.yaml`, nhắm vào điểm yếu nào ở CP2:
- Metric v1 → v2 (bảng):

| Metric | v1 | v2 |
|---|---|---|
| score | | |
| category / priority / escalate | | |
| p95 latency | | |
| cost / item | | |

- Đánh đổi cost/latency so với giới hạn trong policy:
- Release `paused` (judge-timeout) và `promoted`: release id, đường dẫn evidence:
- Link PR có check `eval-gate` xanh:
- So sánh trace v1 và v2 trên cùng một ticket (trace id):

## 6. CP5 — Báo cáo sự cố hotfix

- **Timeline** (giờ, sự kiện, release id): hotfix → gate chặn → override → phát hiện regression → rollback:
- **Thay đổi trong hotfix** (`diff` với v2):
- **Nguyên nhân gốc** và chuỗi bằng chứng: trường bị đổi → biểu hiện trong trace (≥ 2 trace id) → check gate hỏng (giá trị so với ngưỡng):
- **Nếu policy chỉ có ngưỡng tuyệt đối**, lỗi này có bị bắt không? (dẫn số):
- **Override:** reason, ticket. Override nên được kiểm soát thế nào:
- **Rollback:** lệnh, thời gian thực hiện, vì sao nhanh hơn rollback code:
- **Phòng ngừa:** bạn sẽ đổi gì trong policy/quy trình:
- Link PR có check `eval-gate` đỏ:

## 7. Bonus (bỏ trống nếu không làm)

- B1 — Canary: test bạn tự viết kiểm tra điều gì; vì sao hash ổn định theo session_id vẫn chưa đủ:
- B2 — Drift: PSI, mức cảnh báo, metric production trên dữ liệu cao điểm thay đổi thế nào, ngưỡng cảnh báo đề xuất:

## 8. Khó khăn và cách xử lý

- Lỗi đã gặp (log đã che key), nguyên nhân, cách xử lý:

## 9. Tự đánh giá

- Điểm tự chấm theo `RUBRIC.md` (C1–C6, bonus):
- Điều bạn học được nhiều nhất:

## 10. Tài liệu tham khảo

- Tài liệu đã dùng:
- Công cụ AI đã dùng, dùng cho phần nào:
