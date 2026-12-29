# 🤠 Trực Quan Hóa Dữ Liệu (Data Visualization) — 24KDL1

Kho lưu trữ tài liệu bài giảng, đề cương ôn tập tổng hợp (kèm biểu đồ minh họa) và **Game Đấu Trường Cao Bồi / Quiz Trắc nghiệm 120 câu** cho học phần **Trực Quan Hóa Dữ Liệu** (Khoa Toán-Tin Học, Trường Đại học Khoa học Tự nhiên — ĐHQG TP.HCM), tổng hợp theo 8 bài giảng của **TS. Tô Đức Khánh**.

## 🌐 Chơi Online & Tải Tài Liệu Trực Tiếp

- **Chơi Game & Làm Quiz Online:** https://sanghoang1209.github.io/data-visualization/
- **Đọc / Tải Đề cương PDF (18 trang):** https://sanghoang1209.github.io/data-visualization/On_Tap_Truc_Quan_Hoa_Du_Lieu.pdf

## 📁 Cấu trúc thư mục

| Tệp / Thư mục | Mô tả |
| :--- | :--- |
| `bài giảng/` | 8 slide bài giảng gốc (`lecture_01` → `lecture_08`) của TS. Tô Đức Khánh |
| `On_Tap_Truc_Quan_Hoa_Du_Lieu.pdf` | Đề cương ôn tập tổng hợp 18 trang: Bảng Cheat Sheet chọn biểu đồ, lý thuyết & công thức 8 chương kèm ~30 biểu đồ minh họa trích từ bài giảng, phụ lục 16 câu tự luận & đọc biểu đồ kèm gợi ý giải |
| `Quiz_On_Tap_Truc_Quan_Hoa_Du_Lieu.html` | Ứng dụng web **Đấu Trường Cao Bồi** (120 câu: 15 câu/bài × 8 bài, gồm 16 câu đọc biểu đồ trực quan), giao diện Wild West Gamification (Bounty `$`, cấp bậc Sheriff, chuỗi thắng `🔥`) |
| `index.html` | Trang chuyển hướng tự động (giữ nguyên `?room=`) vào `Quiz_On_Tap_Truc_Quan_Hoa_Du_Lieu.html` cho GitHub Pages |

## 🎮 3 Chế độ chơi trong Đấu Trường Cao Bồi

1. **🤠 Đấu 3 Người Online qua Mã Phòng (PeerJS WebRTC P2P):**
   - Chủ phòng tạo mã phòng 5 ký tự và gửi **Link mời (`?room=XXXXX`)** cho 2 người bạn mở trên điện thoại hoặc laptop.
   - **Cơ chế Conflict & Bắn Súng Cao Bồi:**
     - **Đồng thuận đúng:** `+$100` (+ thưởng tốc độ tối đa `+$20`, chuỗi thắng `+$25`).
     - **Conflict 2 phe:** 2 đại diện bước vào màn đọ súng cao bồi 1v1.
     - **Conflict 3 phe (3 đáp án khác nhau):** Đấu loại 2 hiệp — 2 người chốt chậm hơn bắn Hiệp 1, **người thắng qua vòng** bước vào Hiệp 2 bắn với người chốt nhanh nhất.
     - **Công bằng không lệch ping:** Client tự đo phản xạ (`ms`) kể từ lúc hiệu lệnh `DRAW!` bật sáng trên máy mình; bấm sớm bị xử **Cướp cò**.
     - **Luật Sheriff:** Thắng súng & chốt **ĐÚNG `+$200`**; thắng súng nhưng chốt **SAI `−$75`** (người bị bắn nhưng chọn ĐÚNG vẫn nhận **`+$100`**).
2. **🎮 Đấu 3 Người Trên 1 Máy (Offline):**
   - Chơi chung 1 laptop bằng 3 cụm phím riêng (`Q/W/E/R`, `U/I/O/P`, `1/2/3/4`) và bắn súng bằng phím `A` vs `L`.
3. **📖 Tự Ôn Tập 1 Người (Offline):**
   - Luyện 120 câu theo từng chương, lọc riêng 16 câu đọc biểu đồ, xem giải thích chi tiết, thống kê tỷ lệ đúng theo 8 bài và ôn lại câu làm sai.
