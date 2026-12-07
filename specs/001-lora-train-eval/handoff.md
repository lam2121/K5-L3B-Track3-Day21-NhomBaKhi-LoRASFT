# Handoff Contract: Nguyễn Văn Lâm (`2A202604115`) → Nguyễn Trọng Khiêm (`2A202604109`) (Sau CP2 & CP3)

> Người 1 điền file này ngay khi xong `steps/2_train.py` và `steps/3_compare.py`, rồi push lên Git để Người 2 tải adapter làm CP4 và điền `submission/REPORT.md`.

## 1. Link Adapter (Gitignored)
- **Adapter Link (Drive / HF):** `[dán link mở được vào đây]`
- **Nhãn Adapter (`live` / `recorded`):** `[live hoặc recorded]`
- **Máy chạy train & eval:** `[ví dụ: Google Colab T4 GPU]`

## 2. Thông số Train (từ `adapters/n21-lora/train_meta.json`) — cho `REPORT.md §2`
- **Config:** `r=[16], α=[32], target=[all-linear], lr=[2e-4], epochs=[1.0]`
- **Rows:** `[số dòng]` (`supervised_share`: `[%]`)
- **Trainable params:** `[số]`
- **Thời gian train:** `[số] phút`
- **Loss đầu → cuối:** `[số] → [số]` (kèm 1 câu nhận xét ngắn từ Người 1)

## 3. Kết quả So sánh (từ `results/compare.json` & `results/summary.md`) — cho `REPORT.md §3`
- **k:** `[3]`
- **Base best prompt mode:** `[zero / few / many]`
- **Base best `pass^k`:** `[số 2 chữ số thập phân, ví dụ 0.xx]` · **`tokens / solved`:** `[số]`
- **Adapted (`zero`) `pass^k`:** `[số 2 chữ số thập phân]` · **`tokens / solved`:** `[số]`
- **Regression (`sql`, `few`):** `[base] → [adapted]` (`delta`: `[số]`)
- **Top failure reasons ghi nhận:** `[tóm tắt ngắn từ results/adapted-tool-zero.json]`

## 4. Bonus Training (nếu có) — cho `REPORT.md`
- **Thí nghiệm:** `[ví dụ: --contracts tool sql hoặc --target q_proj,v_proj]`
- **File kết quả:** `results/bonus/[tên file]`
- **Số liệu tóm tắt:** `[điền]`
