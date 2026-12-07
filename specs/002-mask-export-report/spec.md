# Feature Specification: Mask Audit, GGUF Export & Verification (Người 2)

**Feature Branch**: `feat/002-mask-export-report`
**Owner**: Nguyễn Trọng Khiêm · `2A202604109` (Data/Mask Audit, Export & Verification Lead)
**Created**: 2026-12-07
**Status**: Ready for Execution

## User Scenarios & Testing *(mandatory)*

### Story 1 - Mask Audit & Data Inspection (CP1) (Priority: P1)
Người 2 thực hiện Mask Audit trước khi huấn luyện, kiểm tra trực quan token nào mang loss (`decision` vs `everything`), xác minh tool result không bị tính loss và viết phân tích chuyên môn.

**Acceptance Scenarios**:
1. **Given** môi trường Python có `transformers` (Colab/Linux/Mac), **When** chạy `python steps/1_mask_audit.py` và `python steps/1_mask_audit.py --mode everything`, **Then** sinh `results/mask_audit.json` và `submission/mask_audit.md` với `tool_results_supervised == False` và `prompt_alignment_ok == True`.
2. **Given** file `submission/mask_audit.md` tự sinh, **When** Người 2 viết 3–5 câu nhận xét vào mục `## Nhận xét của bạn` và xóa dòng `<!-- auto -->`, **Then** `verify.py` báo `PASS 1` cho cả 2 tiêu chí Mask Audit.

### Story 2 - GGUF Export & Round-trip Evaluation (CP4) (Priority: P1)
Người 2 nhận `adapters/n21-lora` (từ link Drive/HF của Người 1) và `results/adapted-tool-zero.json`, chạy merge + convert GGUF + quantize (`Q8_0`, `Q4_K_M`) + serve trên `llama-server --jinja` trên Google Colab (Linux) để kiểm tra round-trip.

**Acceptance Scenarios**:
1. **Given** đã có `adapters/n21-lora` và `results/adapted-tool-zero.json` trên Colab/Linux, **When** chạy `python steps/4_export.py --adapter adapters/n21-lora --limit 30`, **Then** sinh `results/export-n21-*.json` và `results/export.json` có ít nhất 2 file GGUF và `template_in_gguf == True`.
2. **Given** file GGUF tạo trong `out/`, **When** upload `out/*.gguf` lên Drive/HF, **Then** có link tải mở được để gắn vào `submission/REPORT.md`.

### Story 3 - Final Report Integration & Verification (Priority: P1)
Người 2 tổng hợp kết quả từ CP1, `handoff.md` của Người 1, CP4 và thí nghiệm bonus (nếu có) vào `submission/REPORT.md`, chạy `python verify.py` đạt `0 FAIL`.

**Acceptance Scenarios**:
1. **Given** đầy đủ `results/*.json`, `submission/mask_audit.md` và `specs/001-lora-train-eval/handoff.md`, **When** điền sạch `submission/REPORT.md` và chạy `python verify.py`, **Then** toàn bộ check ra `PASS`/`INFO` và exit code `0` (`0 FAIL`).

### Story 4 - Bonus Export / Micro-Sweep (Priority: P2)
Người 2 chạy thử nghiệm `--no-template-kwargs` (+2đ) sau khi sao lưu `results/export.json` bản chuẩn, và/hoặc chạy micro-sweep `r` / `lr` (+5đ) trên Colab T4 riêng của Người 2, lưu vào `results/bonus/`.

## Requirements *(mandatory)*

- **FR-001**: Chạy `steps/1_mask_audit.py` và hoàn thiện `submission/mask_audit.md` (xóa `<!-- auto -->`).
- **FR-002**: Chạy `steps/4_export.py --adapter adapters/n21-lora --limit 30` trên **Linux/Colab** (không chạy trên Windows vì `export.fetch_binaries()` chỉ hỗ trợ tự tải trên Linux/Colab).
- **FR-003**: Hợp nhất tất cả số liệu khớp chính xác 100% với `results/*.json` vào `submission/REPORT.md`.
- **FR-004**: Chạy `python verify.py` cho tới khi `0 FAIL`.
- **NFR-001 (Zero Overlap)**: Người 2 **KHÔNG** chỉnh sửa `results/base-*.json`, `results/adapted-*.json`, `results/compare.json`, `results/summary.md`, `specs/001-lora-train-eval/*`, và `TEAM.md` (chỉ gửi thông tin cá nhân cho Người 1 chốt `TEAM.md`).
- **NFR-002 (Đường tự do — nếu nhóm chọn)**: Người 2 phụ trách thêm việc kiểm tra overlap (`--data ... --split 0.15 --bench ...`), viết `submission/DATA_CARD.md`, nộp `results/free_check.json`, và chạy `4_export.py` với cờ `--bench`.

## Success Criteria *(mandatory)*

- **SC-001**: `python verify.py` trả về `0 FAIL`.
- **SC-002**: `submission/REPORT.md` không còn `[điền …]`, 2 con số `pass^k` khớp chính xác `results/compare.json`, có link adapter + link GGUF mở được, và ghi rõ công cụ AI đã dùng.
- **SC-003**: `results/export.json` bản chuẩn có `same_task_ids == True`, `template_in_gguf == True`, `template_kwargs_sent == True`.
