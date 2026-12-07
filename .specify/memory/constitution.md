# LAB 21 Constitution · Nhóm Ba Khí (`K5-L3B-Track3-Day21-NhomBaKhi-LoRASFT`)

> Tài liệu gốc theo chuẩn **GitHub Spec Kit (`spec-kit`)**: quy định nguyên tắc bất biến, chuẩn đo lường trung thực và **ma trận phân chia file không trùng lặp** cho 2 thành viên.

## 1. Mục tiêu bài Lab

Trả lời câu hỏi thực nghiệm:
> **"Model `Qwen/Qwen3-0.6B` đã fine-tune bằng LoRA SFT có thắng được chính nó khi dùng prompt tốt nhất (`zero` / `few` / `many`) trên cùng tập dev task IDs hay không?"**

- Điểm số chấm theo **chất lượng đo lường trung thực** (`RUBRIC.md`: 100 điểm bắt buộc + tối đa 10 điểm bonus), **không** chấm theo việc adapter có thắng base hay không.
- Hỗ trợ 2 hướng đi: **Đường LogiX (mặc định)** hoặc **Đường tự do** (chọn 1, thống nhất trước khi thực thi).

## 2. Nguyên tắc kỹ thuật bất biến (Non-Negotiable Invariants)

1. **Loss Masking (CP1):**
   - Chỉ tính loss trên **quyết định cuối** của trợ lý (`mode="decision"` → `<tool_call>…</tool_call><|im_end|>`).
   - **Tuyệt đối không** tính loss lên `<tool_response>` (tool result là observation từ môi trường).
   - Prompt lúc inference phải là **prefix chính xác** của text lúc train (`prompt_alignment()["ok"] == True`).
2. **Chống rò rỉ dữ liệu (CP2):**
   - Tách split theo `task_id` / `group`, không tách theo từng dòng quyết định (`assert_no_leak`).
   - Chỉ train trên trajectory đạt `verdict.ok == True` sau bước khử trùng lặp.
   - Không chọn adapter dựa trên training loss; phải đánh giá bằng benchmark bước 3.
3. **So sánh công bằng & Regression (CP3):**
   - Base model phải được chạy ít nhất `zero` và `few` trên **cùng tập `task_ids` và cùng `k=3`**, giữ prompt tốt nhất làm baseline.
   - Phải đo regression trên contract không train (`sql` nếu train `tool`, trừ khi dùng đường tự do có lý do trong `REPORT.md`).
   - Gắn nhãn trung thực `live` hoặc `recorded` (`--label recorded` nếu dùng adapter của GV).
4. **Export Round-Trip (CP4):**
   - File GGUF sau merge/quantize (`f16`, `Q8_0`, `Q4_K_M`) phải được chạy lại bằng `llama-server --jinja` trên cùng dev slice (`--limit 30`) để kiểm chứng chat template nhúng trong GGUF.
   - **Cảnh báo hệ điều hành:** `labkit/export.py` chỉ tự tải binary `llama.cpp` trên **Linux/Colab** (hoặc macOS qua `brew`). Không chạy bước 4 trực tiếp trên Windows thiếu `llama-server`/`llama-quantize`.
5. **Trung thực & Vệ sinh Repo:**
   - Mọi số liệu trong `submission/REPORT.md` phải khớp chính xác 100% với `results/*.json` (bịa/lệch số: `0đ` Trung thực và `-30đ`).
   - **Không commit** `adapters/*`, `out/*`, `.env`, `HF_TOKEN` hay bất kỳ secret nào.
   - Ghi rõ công cụ AI đã dùng trong `submission/REPORT.md`.

## 3. Ma trận phân chia công việc cho 2 người (Zero-Overlap Contract)

Để 2 người chạy song song không xung đột Git và không ghi đè file kết quả của nhau, áp dụng phân quyền ghi tuyệt đối như sau:

| Tài nguyên / File | Người 1: Nguyễn Văn Lâm (`2A202604115`) | Người 2: Nguyễn Trọng Khiêm (`2A202604109`) | Ghi chú chống ghi đè |
|---|---|---|---|
| Branch Git | `feat/001-lora-train-eval` | `feat/002-mask-export-report` | Merge về `main` theo thứ tự handoff |
| `adapters/n21-lora/` *(Drive/HF)* | **Owner (Write)** | Read-only (tải về cho CP4) | Gitignored; truyền qua link Drive/HF |
| `results/base-*.json`, `adapted-*.json`, `compare.json`, `summary.md` | **Owner (Write)** | Read-only | Nguyễn Văn Lâm chạy `3_compare.py` 1 lần chuẩn |
| `specs/001-lora-train-eval/handoff.md` | **Owner (Write)** | Read-only | Chứa link adapter + bảng số §2, §3 |
| `results/mask_audit.json`, `submission/mask_audit.md` | Read-only | **Owner (Write)** | Nguyễn Trọng Khiêm chạy CP1 & viết nhận xét |
| `out/` *(Drive/HF GGUF)* | Read-only | **Owner (Write)** | Gitignored; Nguyễn Trọng Khiêm chạy CP4 trên Colab |
| `results/export-*.json`, `results/export.json` | Read-only | **Owner (Write)** | Nếu chạy `--no-template-kwargs`, backup trước! |
| `submission/REPORT.md` | Đóng góp qua `handoff.md` | **Owner (Write & Merge)** | Chỉ 1 người giữ file để tránh conflict |
| `submission/DATA_CARD.md` *(nếu Đường tự do)* | Read-only | **Owner (Write)** | Dùng khi chọn Free Track |
| `TEAM.md` | **Owner (Write & Chốt LMS)** | Cung cấp thông tin cá nhân | Đã điền sẵn khung cho Lâm & Khiêm; cập nhật "Đã làm gì" và "có" sau khi nộp LMS |
| `results/bonus/` *(tùy chọn +10đ)* | `results/bonus/train_*` | `results/bonus/export_*`, `sweep_*` | Không bao giờ ghi đè `results/*.json` gốc |

## 4. Cổng kiểm tra chất lượng (Quality Gates)

Trước khi coi bài lab hoàn thành:
- [ ] `python -m pytest -q tests` pass toàn bộ test khả dụng.
- [ ] `python verify.py` trả về **`0 FAIL`**.
- [ ] `git status` sạch, `results/` và `submission/` đã commit đầy đủ, không lọt `adapters/` hay `.env`.
- [ ] Cả **2 thành viên** đều đã tự nộp link repo lên LMS trước **23h59 ngày lab (GMT+7)**.
