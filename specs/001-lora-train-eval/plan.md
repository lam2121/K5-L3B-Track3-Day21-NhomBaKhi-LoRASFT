# Implementation Plan: Training LoRA SFT & Fair Comparison (Người 1)

**Branch**: `feat/001-lora-train-eval` | **Spec**: [spec.md](file:///e:/Projects/Lab21Vinuni/K5-L3B-Track3-Day21-NhomBaKhi-LoRASFT/specs/001-lora-train-eval/spec.md)
**Owner**: Nguyễn Văn Lâm · `2A202604115` (Nhóm trưởng — Training & Evaluation Lead)

## Summary
Chạy **song song ngay từ phút 0** trên Google Colab (T4 GPU) bằng `notebooks/Lab21_colab.ipynb` (ô 0 → 0b → Bước 2 → Bước 3) trong lúc Người 2 làm CP1 trên máy/Colab riêng. Sau CP3, commit kết quả JSON + điền `handoff.md` để mở khóa CP4 cho Người 2.

## Constitution Check
- [x] `steps/2_train.py` gọi `assert_no_leak` tự động, không để dev task lọt vào train.
- [x] `steps/3_compare.py` chạy cùng dev `task_ids`, cùng `k=3`, lấy prompt tốt nhất của base (`zero`/`few`).
- [x] Không commit `adapters/*` hay secret/token.
- [x] Tuân thủ Zero-Overlap Matrix: không chạm `submission/REPORT.md`, `submission/mask_audit.md`, `results/export*.json`.

## Owned Files & Directories
- **Write (Git-tracked)**:
  - `results/base-tool-zero.json`, `results/base-tool-few.json`, `results/base-sql-few.json`
  - `results/adapted-tool-zero.json`, `results/adapted-sql-few.json`
  - `results/compare.json`, `results/summary.md`
  - `specs/001-lora-train-eval/handoff.md`
  - `TEAM.md`
  - *(Bonus tùy chọn)* `results/bonus/train_*`
- **Write (Gitignored — Upload Drive/HF)**:
  - `adapters/n21-lora/` (gồm `adapter_config.json`, `adapter_model.safetensors`, `train_meta.json`)
- **Read / Inputs**:
  - `data/tasks.jsonl`, `data/trajectories.jsonl`, `steps/2_train.py`, `steps/3_compare.py`
  - *(Từ Người 2 ở cuối)* xác nhận MSSV, phần đóng góp & trạng thái nộp LMS cho `TEAM.md`

## Execution Phases
1. **Phase 1 (t=0 → 5'):** Tạo nhánh `feat/001-lora-train-eval`, thiết lập Colab T4 GPU (`notebooks/Lab21_colab.ipynb`), chạy `pytest -q tests`.
2. **Phase 2 (t=5' → 50' — CP2):** Chạy `2_train.py --smoke`, sau đó `2_train.py`. Nén & upload `adapters/n21-lora` lên Google Drive / Hugging Face.
3. **Phase 3 (t=50' → 75' — CP3):** Chạy `3_compare.py --adapter adapters/n21-lora`. Kiểm tra `results/compare.json` và `results/summary.md`.
4. **Phase 4 (t=75' → 80' — Handoff ngay cho Người 2):** Điền `specs/001-lora-train-eval/handoff.md`, commit & push `results/*.json`, `results/summary.md`, `handoff.md` lên `main` (hoặc gửi link Drive/HF cho Người 2 tải về chạy CP4 ngay).
5. **Phase 5 (t=80' → 105' — Bonus & Chốt `TEAM.md`):** Chạy 1 thí nghiệm bonus (`--contracts tool sql` hoặc `--target q_proj,v_proj`), lưu output vào `results/bonus/` (KHÔNG ghi đè `results/compare.json`), cập nhật `TEAM.md` và nộp link repo lên LMS.
