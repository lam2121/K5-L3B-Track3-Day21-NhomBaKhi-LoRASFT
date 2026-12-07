# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Văn Lâm (2A202604115), Nguyễn Trọng Khiêm (2A202604109) · CP1: Windows CPU · CP2–CP3: Colab Tesla T4 · CP4: Docker Linux, RTX 3050 Ti · Adapter: `live`, do nhóm train
Đường: LogiX · Model: `Qwen/Qwen3-0.6B`
Repo: K5-L3B-Track3-Day21-NhomBaKhi-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter: [n21-lora.zip](https://drive.google.com/file/d/17QMl7ztFgTdJrhNqzphRS61fckMdq8n8/view?usp=drivesdk) · Link GGUF: [f16](https://drive.google.com/file/d/1oRWf-ctGmJ_bycpyZvV_ql-vTgbw-qf3/view?usp=drivesdk), [Q8_0](https://drive.google.com/file/d/1LmbHQ1ddq6133Fs-PATEaF1bWuj19TXj/view?usp=drivesdk), [Q4_K_M](https://drive.google.com/file/d/1joLHcz1G8MQHt4jpSAGUDOBVx7cIJRkq/view?usp=drivesdk) · Thư mục Drive chung (gồm cả Bonus `n21-both.zip`): [Lab21_NhomBaKhi](https://drive.google.com/drive/folders/1Iaj3qAsj1fI-1K_BNnYPfOB75DyXBx5A?usp=sharing) · Công cụ AI đã dùng: Codex, Antigravity

## 1 · Mask audit
Ở quyết định thứ 3 của `A-0002`, mask `decision` tính loss trên 37/1194 token (3,1%), gồm lệnh gọi `assign_vehicle` và token kết thúc `<|im_end|>`.
Các `<tool_response>` là dữ liệu đầu vào để chọn xe nên được che khỏi loss, và prompt inference khớp phần đầu của row train.

## 2 · Train
Train contract `tool` với `r=16`, `α=32`, `all-linear`, `lr=2e-4`, 1 epoch, batch hiệu dụng 8 và seed 21. Sau lọc verdict và khử trùng, tập train có 1040 row tách theo `task_id`, với 3,08% token chịu loss. Lần train mất 11,4 phút và cập nhật 10.092.544 tham số.
Loss giảm từ `0.6464` ở step 5 xuống `0.0047` ở step 130. Hiệu quả trên dev được đo qua trạng thái cuối của bài toán và scorer ở bước chấm.

## 3 · Base vs adapted trên cùng dev task IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13283 |
| adapted | zero | 1.00 | 3396 |
| regression SQL (base → adapted) | few | 0.17 → 0.18 | — |

Trên 60 task `tool` dev, adapter `zero` có `pass^k` cao hơn base `few` và dùng khoảng 74% ít token hơn trên mỗi lượt PASS. Trên 60 task SQL dev, `pass^k` tăng từ `0.1667` lên `0.1833`.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF, cùng 30 task) | — | 1.0000 |
| `n21-f16.gguf` | 1198.2 | 0.9667 |
| `n21-Q8_0.gguf` | 639.4 | 0.9667 |
| `n21-Q4_K_M.gguf` | 396.7 | 0.9667 |

Cả ba GGUF có cùng chat template và được chấm với `llama-server b12977 --jinja`, `enable_thinking=false`, trên đúng 30 task `tool` của lượt HF. Mỗi bản GGUF đạt 29/30 task PASS đủ cả 3 lượt, so với 30/30 trước export. `Q4_K_M` nhỏ hơn khoảng 67% so với `f16` và đạt cùng `pass^k` trên lát cắt này.

## 5 · Điều chúng tôi chưa chắc
CP3 đo 60 task dev mỗi contract và CP4 dùng 30 task `tool` trong số đó, với 3 lượt mỗi task. Nhóm train một lần với seed 21. Hugging Face và `llama.cpp` khác nhau về độ chính xác số học và cách lấy mẫu, nên chênh lệch HF–GGUF phản ánh cả thay đổi backend lẫn quá trình export.

## Bonus · Train cả hai contract (`--contracts tool sql`, +5đ)
- Thực nghiệm (`results/bonus/both-*`, `1407` row: `1040` tool + `367` sql, `176` step, `14,3` phút trên T4): `tool (zero)` đạt `pass^k = 0.98` (`0.9833`, `3434` tok/solved, giảm nhẹ `0.0167` so với train riêng `tool`), còn `sql (few)` nhảy từ `0.17` (base) / `0.18` (adapter chỉ train `tool`) lên **`0.85`** (`0.8500`, `format = 1.00`, `574` tok/solved).
- **Lúc này đo regression bằng gì?** Khi đã train cả `tool` và `sql`, không còn contract nào chưa train trong LogiX nữa (trường `regression` trong `both-compare.json` thực chất chấm lại chính `sql` vừa được học). Để đo regression thật (kiểm tra model có quên năng lực ngoài phân phối hay không), cần dùng một **benchmark thứ 3 ngoài tập train** (ví dụ tập hỏi-đáp/suy luận tiếng Việt tổng quát hoặc benchmark đường tự do qua `--regress`).
