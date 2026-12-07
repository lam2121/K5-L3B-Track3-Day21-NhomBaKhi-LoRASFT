# Tasks: Mask Audit, GGUF Export & Verification (Người 2)

**Input**: `specs/002-mask-export-report/spec.md` & `plan.md`
**Owner**: Nguyễn Trọng Khiêm (`2A202604109`)

## Phase 1: Setup & CP1 Mask Audit (t=0 → 20′) [P]
- [ ] T201 [P] Tạo nhánh riêng: `git checkout -b feat/002-mask-export-report`
- [ ] T202 [P] Trên Colab (hoặc máy có `transformers` + mạng tải tokenizer Qwen3-0.6B), cài `pip install -r requirements.txt` và chạy `python -m pytest -q tests` (kiểm tra tất cả 40–43 test kể cả `test_mask_real_tokenizer.py` đều pass).
- [ ] T203 [P] Chạy CP1:
  - `python steps/1_mask_audit.py`
  - `python steps/1_mask_audit.py --mode everything`
  - Đọc kỹ phần màu xanh (supervised) vs xám (context) và đối chiếu `data/README.md` (kiểm tra nhanh vài row PASS trong `data/trajectories.jsonl`).
- [ ] T204 [P] Mở `submission/mask_audit.md`, viết **3–5 câu nhận xét** vào `## Nhận xét của bạn` (nêu rõ: phần nào mang loss ~3%, vì sao loại `<tool_response>`, tại sao inference prompt phải là prefix, và tác hại nếu dùng `--mode everything`), sau đó **xóa dòng `<!-- auto -->`**.

## Phase 2: Song song trong lúc chờ Người 1 train (t=20′ → 75′) [P]
- [ ] T205 [P] Viết trước mục `## 1 · Mask audit` và khung `## 5 · Điều chúng tôi chưa chắc` trong `submission/REPORT.md` (chú ý ghi nhận giới hạn đo như số task dev, `k=3`, 1 seed, khác biệt máy HF vs llama.cpp).
- [ ] T206 [P] *(Tùy chọn Bonus +5đ trên Colab T4 riêng của Người 2)*: Chạy thử biến thể micro-sweep (ví dụ `--r 4 --alpha 8 --out adapters/sweep-r4` hoặc `--lr 5e-4 --out adapters/sweep-lr5e4`), đánh giá và lưu bản so sánh vào `results/bonus/sweep_*.json` (TUYỆT ĐỐI không commit `results/compare.json` hay `results/adapted-*.json` từ nhánh bonus này!).

## Phase 3: CP4 — Export GGUF & Round-trip (20′ — Sau handoff của Người 1)
- [ ] T207 Pull `results/adapted-tool-zero.json`, `results/compare.json`, `specs/001-lora-train-eval/handoff.md` từ nhánh đã merge của Người 1.
- [ ] T208 Tải `adapters/n21-lora` từ link Drive/HF của Người 1 giải nén vào đúng đường dẫn `adapters/n21-lora/` trên môi trường **Colab Linux** (không chạy bước này trên Windows).
- [ ] T209 Chạy CP4: `python steps/4_export.py --adapter adapters/n21-lora --limit 30` *(thêm `--port 8091` nếu port 8090 bận)*.
- [ ] T210 Upload `out/n21-f16.gguf`, `out/n21-Q8_0.gguf`, `out/n21-Q4_K_M.gguf` lên Drive/HF và lưu link công khai.

## Phase 4: Bonus Export, Ghép Report & Verify (Chốt nộp)
- [ ] T211 *(Tùy chọn Bonus +2đ)*: Sao lưu `results/export.json` và `results/export-n21-*.json` sang `out/export_backup/` (thư mục đã nằm trong `.gitignore`), chạy `python steps/4_export.py --adapter adapters/n21-lora --limit 30 --quants Q4_K_M --no-template-kwargs`, lưu kết quả thí nghiệm vào `results/bonus/export-no-kwargs.json`, rồi khôi phục lại `results/export.json` và `results/export-n21-*.json` bản chuẩn!
- [ ] T212 Hoàn thiện toàn bộ `submission/REPORT.md`: điền header (link adapter, link GGUF, máy chạy, công cụ AI đã dùng), ghép §2 & §3 từ `handoff.md`, điền bảng §4 từ `results/export.json`, kiểm tra **không còn ô `[điền …]`** và 2 số `pass^k` khớp chính xác 2 chữ số thập phân với `results/compare.json`.
- [ ] T213 Chạy `python verify.py` → xác nhận **`0 FAIL`**.
- [ ] T214 Commit & push `results/mask_audit.json`, `results/export*.json`, `submission/mask_audit.md`, `submission/REPORT.md` (và `results/bonus/` nếu có) lên `main`.
- [ ] T215 Gửi thông tin cá nhân (Họ tên, MSSV, tóm tắt, % đóng góp, xác nhận đã nộp LMS) cho Người 1 chốt `TEAM.md` và tự nộp link repo lên LMS trước 23h59 GMT+7.
