# Feature Specification: Training LoRA SFT & Fair Comparison (Người 1)

**Feature Branch**: `feat/001-lora-train-eval`
**Owner**: Nguyễn Văn Lâm · `2A202604115` (Nhóm trưởng — Training & Evaluation Lead)
**Created**: 2026-12-07
**Status**: Ready for Execution

## User Scenarios & Testing *(mandatory)*

### Story 1 - Smoke & Full LoRA SFT Training (CP2) (Priority: P1)
Người 1 thực thi pipeline huấn luyện LoRA SFT trên contract `tool` (`Qwen/Qwen3-0.6B`) trên GPU (Google Colab T4) với cấu hình chuẩn và kiểm tra không rò rỉ dữ liệu dev.

**Acceptance Scenarios**:
1. **Given** repo đã cài `requirements.txt` trên Colab T4, **When** chạy `python steps/2_train.py --smoke`, **Then** pipeline chạy xong 32 dòng trong ~1–2 phút và sinh `adapters/n21-lora-smoke/adapter_config.json`.
2. **Given** smoke test thành công, **When** chạy `python steps/2_train.py`, **Then** hoàn tất training `r=16, alpha=32, all-linear, lr=2e-4, 1 epoch` và sinh `adapters/n21-lora/adapter_config.json` + `train_meta.json` (hoặc kích hoạt phương án dự phòng `--label recorded` nếu hết giờ).

### Story 2 - Base vs Adapted & Regression Evaluation (CP3) (Priority: P1)
Người 1 chạy benchmark công bằng trên cùng dev `task_ids` (`k=3`) giữa base (`zero`, `few`, tùy chọn `--many`) và adapted (`zero`), đồng thời kiểm tra regression trên contract `sql` (`few`).

**Acceptance Scenarios**:
1. **Given** có `adapters/n21-lora`, **When** chạy `python steps/3_compare.py --adapter adapters/n21-lora`, **Then** sinh đủ `results/base-tool-*.json`, `results/base-sql-few.json`, `results/adapted-tool-zero.json`, `results/adapted-sql-few.json`, `results/compare.json`, `results/summary.md`.
2. **Given** đã có kết quả CP2 + CP3, **When** điền `specs/001-lora-train-eval/handoff.md` và push lên nhánh/main, **Then** Người 2 có đủ link adapter (Drive/HF) + `results/adapted-tool-zero.json` để chạy ngay CP4 và ghép `submission/REPORT.md` mà không xung đột file.

### Story 3 - Bonus Training Ablation & Team Sign-off (Priority: P2)
Người 1 thực hiện 1 thí nghiệm bonus về training (ví dụ `--contracts tool sql` +5đ hoặc `--target q_proj,v_proj` +3đ) vào thư mục riêng `results/bonus/`, và hoàn thiện `TEAM.md`.

**Acceptance Scenarios**:
1. **Given** đã backup/commit `results/` bản chuẩn, **When** chạy bonus sang `--out adapters/n21-bonus-*` và lưu kết quả vào `results/bonus/`, **Then** không làm thay đổi `results/compare.json` hay `results/adapted-tool-zero.json` gốc.

## Requirements *(mandatory)*

- **FR-001**: Huấn luyện adapter `adapters/n21-lora` bằng `steps/2_train.py` (không dùng loss để chọn model).
- **FR-002**: Chạy `steps/3_compare.py` để tạo `results/base-*.json`, `results/adapted-*.json`, `results/compare.json`, `results/summary.md`.
- **FR-003**: Upload `adapters/n21-lora` lên Hugging Face hoặc Google Drive và ghi link vào `specs/001-lora-train-eval/handoff.md`.
- **FR-004**: Quản lý `TEAM.md` (điền thông tin nhóm, vai trò, đóng góp và xác nhận nộp link LMS).
- **NFR-001 (Zero Overlap)**: Người 1 **KHÔNG** chỉnh sửa `submission/mask_audit.md`, `results/mask_audit.json`, `submission/REPORT.md`, `submission/DATA_CARD.md`, `results/export*.json`.
- **NFR-002 (Đường tự do — nếu nhóm chọn)**: Thay lệnh mặc định bằng `--data data/custom/train.jsonl --out adapters/my-lora` và `--bench data/custom/dev.jsonl --scorer <scorer>` (sau khi nhận file tách từ Người 2).

## Success Criteria *(mandatory)*

- **SC-001**: `adapters/n21-lora/adapter_config.json` và `train_meta.json` tồn tại; link Drive/HF mở được công khai/cho GV.
- **SC-002**: `results/compare.json` có đủ `pass_k.base_best`, `pass_k.adapted`, `tokens_per_solved`, `regression`, và mọi run JSON đều có `label` là `live` hoặc `recorded`.
- **SC-003**: `TEAM.md` không còn ô `[điền]` và đủ thông tin của cả 2 thành viên.
