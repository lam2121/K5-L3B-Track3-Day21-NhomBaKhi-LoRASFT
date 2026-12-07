# Implementation Plan: Mask Audit, GGUF Export & Verification (Người 2)

**Branch**: `feat/002-mask-export-report` | **Spec**: [spec.md](file:///e:/Projects/Lab21Vinuni/K5-L3B-Track3-Day21-NhomBaKhi-LoRASFT/specs/002-mask-export-report/spec.md)
**Owner**: Nguyễn Trọng Khiêm · `2A202604109` (Data/Mask Audit, Export & Verification Lead)

## Summary
Người 2 **khởi chạy song song ngay từ phút 0** ở CP1 (`1_mask_audit.py` + kiểm tra dữ liệu + soạn khung `REPORT.md`), tận dụng GPU Colab riêng để chạy bonus micro-sweep trong lúc chờ Người 1 train CP2+CP3. Ngay khi Người 1 hoàn tất handoff, Người 2 chạy CP4 (`4_export.py` trên Colab Linux), ghép `submission/REPORT.md` và chạy `verify.py`.

## Constitution Check
- [x] `submission/mask_audit.md` kiểm chứng `tool_results_supervised == False` và giải thích rõ ràng.
- [x] Chạy CP4 trên môi trường Linux/Colab để `export.fetch_binaries()` tải đúng `llama.cpp` build `b12977`.
- [x] Bảo toàn `results/export.json` bản chuẩn trước khi chạy bonus `--no-template-kwargs`.
- [x] Mọi số liệu trong `submission/REPORT.md` trích xuất nguyên văn từ `results/*.json`.

## Owned Files & Directories
- **Write (Git-tracked)**:
  - `results/mask_audit.json`
  - `submission/mask_audit.md`
  - `results/export-n21-f16.json`, `results/export-n21-Q8_0.json`, `results/export-n21-Q4_K_M.json`, `results/export.json`
  - `submission/REPORT.md`
  - *(Nếu Đường tự do)* `submission/DATA_CARD.md`, `results/free_check.json`
  - *(Bonus tùy chọn)* `results/bonus/export-no-kwargs.json`, `results/bonus/sweep_*`
- **Write (Gitignored — Upload Drive/HF)**:
  - `out/` (`merged/`, `n21-f16.gguf`, `n21-Q8_0.gguf`, `n21-Q4_K_M.gguf`)
- **Read / Inputs**:
  - `specs/001-lora-train-eval/handoff.md` + `results/compare.json` + `results/adapted-tool-zero.json` (từ Người 1)
  - `adapters/n21-lora/` (tải từ link Drive/HF của Người 1)

## Execution Phases
1. **Phase 1 (t=0 → 20' — CP1 song song):** Chạy `1_mask_audit.py` + `--mode everything`, đọc `data/README.md`, hoàn thiện `submission/mask_audit.md` (xóa `<!-- auto -->`).
2. **Phase 2 (t=20' → 75' — Chuẩn bị & Bonus song song trong khi chờ CP2+CP3):**
   - Khởi tạo nội dung §1 và khung §5 của `submission/REPORT.md`.
   - *(Bonus tùy chọn trên Colab T4 của Người 2)*: Chạy micro-sweep 1–2 biến thể (`--r 4` hoặc `--r 64`, `--lr 5e-5` hoặc `5e-4`) lưu vào `adapters/bonus-*` và `results/bonus/sweep_*` (không đụng `results/*.json` gốc).
3. **Phase 3 (t=75' → 95' — CP4 Export trên Colab Linux):** Pull `main` lấy `results/adapted-tool-zero.json`, tải `adapters/n21-lora` về thư mục `adapters/n21-lora/`, chạy `steps/4_export.py --adapter adapters/n21-lora --limit 30`, upload file `.gguf` lên Drive/HF.
4. **Phase 4 (t=95' → 105' — Bonus Export, Ghép Report & Verify):**
   - *(Bonus +2đ)*: Copy `results/export.json` sang chỗ an toàn, chạy `steps/4_export.py --adapter adapters/n21-lora --limit 30 --quants Q4_K_M --no-template-kwargs`, lưu kết quả thí nghiệm vào `results/bonus/export-no-kwargs.json` và khôi phục `results/export*.json` chuẩn!
   - Ghép đủ §1–§5 vào `submission/REPORT.md`, chạy `python verify.py` (`0 FAIL`), push lên repo, gửi thông tin cá nhân cho Người 1 điền `TEAM.md` và tự nộp link repo lên LMS.
