# LAB 21 · Nhóm

Tên nhóm: NhomBaKhi · Lớp: L3B · Repo: K5-L3B-Track3-Day21-NhomBaKhi-LoRASFT

| STT | Họ và tên | MSSV | Vai trò | Đã nộp link LMS |
|---|---|---|---|---|
| 1 | Nguyễn Văn Lâm (trưởng nhóm) | 2A202604115 | Trưởng nhóm · CP2 (Train LoRA), CP3 (So sánh & Regression), chốt TEAM.md | chưa |
| 2 | Nguyễn Trọng Khiêm | 2A202604109 | CP1 (Mask Audit), CP4 (Export GGUF), tổng hợp REPORT & Verify | chưa |

# Cá nhân

Mỗi thành viên có một mục, đặt tên theo mẫu `## HoVaTen-MSSV` (không dấu).

## NguyenVanLam-2A202604115

- Checkpoint đã làm: CP2, CP3, Bonus (`--contracts tool sql`)
- Đã làm gì: Thiết lập cấu trúc GitHub Spec Kit cho nhóm, cấu hình notebook Colab T4, chạy huấn luyện LoRA (`adapters/n21-lora`, 1040 rows, 11.4 phút) và so sánh base (`zero`/`few`) vs adapted (`zero`) + regression SQL trên đủ 60 dev task (`k=3`). Thực hiện thêm thí nghiệm Bonus train cả hai contract (`tool` + `sql`, 1407 rows) và đẩy adapter lên Google Drive.
- Đóng góp: 50%

## NguyenTrongKhiem-2A202604109

- Checkpoint đã làm: CP1, CP4
- Đã làm gì: Thực hiện Mask Audit (`steps/1_mask_audit.py`) và viết phân tích cơ chế masking trong `submission/mask_audit.md`. Chạy export GGUF (`f16`, `Q8_0`, `Q4_K_M`), kiểm thử round-trip với `llama-server b12977` trên lát cắt 30 task dev, upload các bản GGUF lên Drive và tổng hợp `submission/REPORT.md`.
- Đóng góp: 50%
