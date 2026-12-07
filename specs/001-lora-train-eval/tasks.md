# Tasks: Training LoRA SFT & Fair Comparison (Người 1)

**Input**: `specs/001-lora-train-eval/spec.md` & `plan.md`
**Owner**: Nguyễn Văn Lâm (`2A202604115` — Nhóm trưởng)

## Phase 1: Setup & Branch Isolation (t=0) [P]
- [ ] T101 [P] Kiểm tra quyền repo GitHub `K5-L3B-Track3-Day21-NhomBaKhi-LoRASFT` (đảm bảo Người 2 có quyền push và GV/TA truy cập được nếu private).
- [ ] T102 [P] Tạo nhánh riêng: `git checkout -b feat/001-lora-train-eval`
- [ ] T103 [P] Mở Google Colab (Runtime → **T4 GPU**), clone repo, cài `pip install -r requirements.txt` và xác nhận `python -m pytest -q tests` pass.

## Phase 2: CP2 — Data + LoRA SFT Training (45′) [P]
- [ ] T104 [P] Chạy smoke test kiểm tra pipeline: `python steps/2_train.py --smoke` (xác nhận chạy xong không lỗi, tạo `adapters/n21-lora-smoke`).
- [ ] T105 [P] Chạy train chính thức: `python steps/2_train.py` (`r=16, α=32, all-linear, lr=2e-4, 1 epoch`). *(Nếu hết giờ/lỗi GPU không khắc phục kịp: chuyển sang dùng adapter tham chiếu của GV và ghi nhớ gắn `--label recorded` ở T107)*.
- [ ] T106 Ghi lại `train_meta.json` (số rows, `supervised_share`, `trainable_params`, `wall_s` phút, `loss_log`) và nén/upload `adapters/n21-lora` lên Google Drive hoặc Hugging Face (để link public).

## Phase 3: CP3 — Base vs Adapted & Regression (25′)
- [ ] T107 Chạy so sánh chuẩn: `python steps/3_compare.py --adapter adapters/n21-lora` *(thêm `--limit 20` chỉ khi máy quá chậm; thêm `--label recorded` nếu dùng adapter của GV; tùy chọn `--many` nếu kịp giờ)*.
- [ ] T108 Kiểm tra file sinh ra: `results/base-tool-zero.json`, `results/base-tool-few.json`, `results/base-sql-few.json`, `results/adapted-tool-zero.json`, `results/adapted-sql-few.json`, `results/compare.json`, `results/summary.md`. Đảm bảo mọi file đều có `"label": "live"` (hoặc `"recorded"` đúng thực tế).

## Phase 4: Handoff cho Người 2 (Mở khóa CP4 & REPORT.md)
- [ ] T109 Điền đầy đủ số liệu thực tế và link adapter vào `specs/001-lora-train-eval/handoff.md`.
- [ ] T110 Commit và push `results/base-*.json`, `results/adapted-*.json`, `results/compare.json`, `results/summary.md`, `specs/001-lora-train-eval/handoff.md` lên `main` (hoặc báo Người 2 pull + tải `adapters/n21-lora` từ link Drive/HF). **Không commit `adapters/`!**

## Phase 5: Bonus (Tùy chọn, song song lúc Người 2 chạy CP4) & Chốt nộp bài
- [ ] T111 *(Bonus +5đ)* Backup `results/*.json` ra tạm, chạy `python steps/2_train.py --contracts tool sql --out adapters/n21-both` và chạy đánh giá, sau đó lưu toàn bộ kết quả bonus vào `results/bonus/both-contracts/` và khôi phục nguyên trạng `results/*.json` chuẩn *(hoặc dùng `--target q_proj,v_proj` cho +3đ)*.
- [ ] T112 Thu thập thông tin (Họ tên, MSSV, tóm tắt 2–3 câu, % đóng góp, xác nhận LMS) từ Người 2, điền hoàn chỉnh `TEAM.md` (xóa dòng `[điền]` và dòng STT 3 nếu chỉ có 2 người), commit & push lên `main`.
- [ ] T113 Tự nộp link repo lên LMS trước 23h59 GMT+7.
