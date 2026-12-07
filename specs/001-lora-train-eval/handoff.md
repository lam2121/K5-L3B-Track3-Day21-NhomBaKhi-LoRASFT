# Handoff Contract: Nguyễn Văn Lâm (`2A202604115`) → Nguyễn Trọng Khiêm (`2A202604109`) (Sau CP2 & CP3)

> Người 1 điền file này ngay khi xong `steps/2_train.py` và `steps/3_compare.py`, rồi push lên Git để Người 2 tải adapter làm CP4 và điền `submission/REPORT.md`.

## 1. Link Adapter (Gitignored)
- **Adapter Link (Drive / HF):** https://drive.google.com/drive/folders/1Iaj3qAsj1fI-1K_BNnYPfOB75DyXBx5A?usp=sharing (`n21-lora.zip`)
- **Nhãn Adapter (`live` / `recorded`):** `live` (adapter do nhóm tự train)
- **Máy chạy train & eval:** `Google Colab Tesla T4 GPU` (`fp16` khi train, `fp32` khi eval)

## 2. Thông số Train (từ `adapters/n21-lora/train_meta.json`) — cho `REPORT.md §2`
- **Config:** `r=16, α=32, target=all-linear, lr=2e-4, epochs=1.0, effective_batch=8`
- **Rows:** `1040` (từ `1058` lượt → `782` sau lọc verdict → `727` sau khử trùng; `supervised_tokens`: `34,400` / `1,118,648` = `3.08%`)
- **Trainable params:** `10,092,544 / 606,142,464` (`1.67%`)
- **Thời gian train:** `11.4 phút` (`685.4s`, `130` steps)
- **Loss đầu → cuối:** `0.6464` (step 5) → `0.0047` (step 130) — loss giảm rất sâu nhưng chỉ phản ánh việc khớp phân phối token trên tập train, không thể dùng thay cho đánh giá end-state trên tập dev ở bước 3.

## 3. Kết quả So sánh (từ `results/compare.json` & `results/summary.md`) — cho `REPORT.md §3`
> Lưu ý cho Khiêm khi điền `REPORT.md`: `verify.py` kiểm tra đúng chuỗi 2 chữ số thập phân `0.27` và `1.00`.

- **k:** `3` (`60` dev task mỗi contract, chạy `live` full không `--limit`)
- **Base best prompt mode:** `few` (`base-tool-zero` chỉ đạt `pass^k = 0.07`, `tokens/solved = 16631`; `base-tool-few` đạt `pass^k = 0.27`)
- **Base best `pass^k`:** `0.27` (`0.2667`, `pass^1 = 0.30`) · **`tokens / solved`:** `13283`
- **Adapted (`zero`) `pass^k`:** `1.00` (`1.0`, `pass^1 = 1.00`) · **`tokens / solved`:** `3396` (giảm ~3.9× so với `base-tool-few`)
- **Regression (`sql`, `few`):** `0.17` (`0.1667`) → `0.18` (`0.1833`) (`delta: +0.0166`, không bị suy giảm trên contract không train; `format` tăng `0.68 → 0.79`)
- **Failures ghi nhận ở `adapted-tool-zero`:** `[]` (0 lỗi trên 180 lượt; trong khi `base-tool-few` lỗi nhiều nhất ở việc chưa đổi trạng thái xe `23`, chưa huỷ lô `11`, huỷ/từ chối hoặc trả lời mà không gọi `get_shipment` `9+6`, thiếu ticket `9`, thiếu tin nhắn `7`).

## 4. Bonus Training (`--contracts tool sql`, +5đ) — cho `REPORT.md`
- **Thí nghiệm:** Train cả 2 contract `--contracts tool sql --out adapters/n21-both` (`1407` rows: `1040` tool + `367` sql, `46,029 / 1,224,073` tokens = `3.76%` supervised, `176` steps, `14.3` phút / `859.3s`, loss `0.8047 → 0.0006`; link adapter: cùng folder Drive `n21-both.zip`).
- **File kết quả:** `results/bonus/both-compare.json`, `results/bonus/both-summary.md`, `results/bonus/both-train_meta.json`, `results/bonus/both-adapted-tool-zero.json`, `results/bonus/both-adapted-sql-few.json`
- **Số liệu đối chiếu (`k=3`, `60` dev tasks/contract, `live`):**
  - `tool (zero)`: `pass^k = 0.98` (`0.9833`, `pass^1 = 0.99`, `tokens/solved = 3434`) — so với chỉ train `tool` (`1.00`) giảm nhẹ `0.0167` (2/180 lượt thiếu `create_ticket`).
  - `sql (few)`: `pass^k = 0.85` (`0.8500`, `pass^1 = 0.88`, `format = 1.00`, `tokens/solved = 574`) — tăng mạnh từ `0.17` (base) / `0.18` (chỉ train `tool`) lên `0.85` (`+0.6833` so với base).
- **Giải thích câu hỏi Bonus ("lúc đó đo regression bằng gì?"):** Khi đã train cả `tool` lẫn `sql`, trong LogiX không còn contract nào chưa train nữa (trường `regression` trong `both-compare.json` thực chất đang chấm lại `sql` đã học, nên không còn là regression check). Muốn đo regression lúc này phải dùng **một benchmark ngoài tập train thứ 3** (ví dụ tác vụ hỏi-đáp tiếng Việt, benchmark suy luận/tổng quát hoặc benchmark tự do khác không nằm trong `tool`/`sql`).
