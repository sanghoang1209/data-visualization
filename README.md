<div align="center">

# 🤠 SUNSET SHOWDOWN — Trực Quan Hóa Dữ Liệu (24KDL1)

**Đấu trường Cao bồi 16-bit Pixel Arcade & Đề cương Ôn tập 120 câu** cho học phần **Trực Quan Hóa Dữ Liệu** (Khoa Toán–Tin Học, Trường ĐH Khoa học Tự nhiên — ĐHQG TP.HCM), biên soạn theo 8 bài giảng của **TS. Tô Đức Khánh**.

[![Play Online](https://img.shields.io/badge/🎮_Chơi_Online-GitHub_Pages-FFD13B?style=for-the-badge&labelColor=1C100D)](https://sanghoang1209.github.io/data-visualization/)
[![PDF Study Guide](https://img.shields.io/badge/📄_Đề_Cương_PDF-18_Trang-FF6B2B?style=for-the-badge&labelColor=1C100D)](https://sanghoang1209.github.io/data-visualization/On_Tap_Truc_Quan_Hoa_Du_Lieu.pdf)
[![Questions](https://img.shields.io/badge/❓_Ngân_Hàng-120_Câu_Bẫy-18A999?style=for-the-badge&labelColor=1C100D)](#-ngân-hàng-câu-hỏi--nội-dung-8-bài)
[![Multiplayer](https://img.shields.io/badge/🌐_P2P_Multiplayer-PeerJS_WebRTC-2ECC71?style=for-the-badge&labelColor=1C100D)](#-chế-độ-chơi--cơ-chế-đấu-súng)

</div>

---

## ✨ Điểm nổi bật của **Sunset Showdown (16-Bit Pixel Arcade)**

- 🎨 **Đồ họa 16-bit & 2 lớp Canvas (`#worldCanvas` + `#fxCanvas`):** Thị trấn hoàng hôn kiểu *Sunset Riders* (mây trôi, kền kền, Saloon & Sheriff nhấp nháy đèn, tia lửa dây ngòi Dynamite, vỏ đạn văng, lỗ đạn, khói súng và mưa xu vàng).
- 🤠 **4 Nhân vật riêng biệt:** **Billy** (Sheriff), **Cormano** (Poncho), **Scarlett** (Thợ Săn), **Doc Iron** (Con Bạc) với 7 tư thế hoạt ảnh (`idle`, `cocked`, `twitch`, `shoot`, `foul`, `victory`, `dead` ngã bệt kèm mũ bay).
- 🔫 **Đấu súng điện ảnh kiểu *Ready Steady Bang*:**
  - Nhịp 3 bước `READY...` → `STEADY...` (cắt cảnh đôi mắt kiểu Sergio Leone + tiếng tim đập) → bẫy gió thổi giả `💨 GIÓ THỔI!` → `BẮN!`.
  - **Bắn trước hạ gục ngay:** Ai bóp cò hợp lệ trước sẽ kết liễu đối thủ tức thì; bấm sớm trước chữ `BẮN!` bị xử **Cướp cò** thua ngay.
  - **Công bằng trên điện thoại & mạng:** Bắt sự kiện `pointerdown` không độ trễ trên màn hình cảm ứng + cửa sổ bù ping **`90ms`** cho `3P ONLINE`.
- 💰 **Cơ chế giữ nhịp & lật kèo:**
  - **🥈 Đạn Bạc (`CƯỢC ×2`):** 2 viên/trận — nhân đôi điểm khi thắng (hoặc `−$100` nếu sai).
  - **🎯 Most Wanted (`WANTED +$120`):** Hạ gục người dẫn đầu ở màn đọ súng để cướp thẳng `+$120`.
  - **👀 Khán giả tương tác:** Người thứ 3 có thể **đặt cược `$30`** và **ném cà chua `🍅` / biểu cảm (`🔥`, `💀`, `👏`)** trực tiếp lên sân khấu.
- 🔊 **Âm thanh Chiptune Web Audio:** Tổng hợp 100% không cần file ngoài (huýt sáo viễn tây, tiếng lên nòng, tiếng súng, tim đập, xu vàng + nhạc nền `[🎵]` bật/tắt tùy ý).

---

## 🎮 Chế độ chơi & Cơ chế đấu súng

| Chế độ | Mô tả | Điều khiển nhanh |
| :--- | :--- | :--- |
| **⚡ Đấu Nhanh với 2 Bot** | Vào trận 3 cao bồi ngay trong 1 chạm để luyện phản xạ & kiến thức | Chọn `1–4` / `A–D` • Đọ súng `SPACE` / Chạm |
| **🌐 3P Online (P2P)** | Tạo mã phòng 5 ký tự / link mời (`?room=XXXXX`) qua PeerJS WebRTC | Bù ping `90ms` • Khán giả cược `$30` & ném `🍅` |
| **🎮 3P Local (1 Máy)** | 3 người chơi chung 1 bàn phím | P1 `QWER` (`S` bạc, `A` bắn) • P2 `UIOP` (`K` bạc, `L` bắn) • P3 `1234` (`0` bạc) • Khán giả `Z/M` cược, `CVBN` emote |
| **🎯 1P Săn Boss** | Chiến đấu với **8 Boss đại diện 8 bài giảng** (*El Gráfico* → *Monte Carlo*), mở Hồ sơ Truy nã (`📜`) & Đọ súng thưởng (có chế độ `⚡ Ôn Nhanh`) | Chọn `1–4` / `A–D` • `←` / `→` chuyển câu • `F` đánh dấu |

---

## 📚 Ngân hàng câu hỏi & Nội dung 8 bài

- **120 câu trắc nghiệm bẫy** (`15` câu/bài × `8` bài), độ dài phương án cân bằng (`25.0%` câu đúng dài nhất — loại bỏ mẹo chọn câu dài nhất).
- **16 câu đọc biểu đồ trực quan** nhúng sẵn ảnh sắc nét (hỗ trợ bấm phóng to toàn màn hình).

<details>
<summary><strong>Xem danh sách 8 Bài giảng & 8 Boss tương ứng</strong></summary>

1. **Bài 1:** Giới thiệu, Dữ liệu & Thẩm mỹ — *Boss: El Gráfico (`$300`)*
2. **Bài 2:** Hệ tọa độ, Trục & Thang màu — *Boss: Mad Scales (`$350`)*
3. **Bài 3:** Biểu đồ dữ liệu định tính — *Boss: Pie Bandit (`$400`)*
4. **Bài 4:** Biểu đồ dữ liệu định lượng — *Boss: Outlier Kid (`$450`)*
5. **Bài 5:** Đa biến, PCA & Phân cụm — *Boss: Dr. Eigen (`$500`)*
6. **Bài 6:** Dữ liệu chuỗi thời gian — *Boss: Chrono Joe (`$550`)*
7. **Bài 7:** Xu hướng & Phân rã thời gian — *Boss: Trend Reaper (`$600`)*
8. **Bài 8:** Kết quả thống kê & Bất định — *Boss: Monte Carlo (`$650`)*

</details>

---

## 📁 Cấu trúc kho lưu trữ

| Tệp / Thư mục | Mô tả |
| :--- | :--- |
| `Quiz_On_Tap_Truc_Quan_Hoa_Du_Lieu.html` | Ứng dụng web **Sunset Showdown** tự chứa hoàn toàn (chơi Offline được cho Local / Solo / Bot) |
| `On_Tap_Truc_Quan_Hoa_Du_Lieu.pdf` | Đề cương ôn tập tổng hợp 18 trang: Cheat Sheet chọn biểu đồ, lý thuyết 8 chương kèm ~30 hình minh họa & phụ lục giải thích |
| `index.html` | Trang chuyển hướng tự động (giữ nguyên `?room=`) cho GitHub Pages |
| `bài giảng/` | 8 slide bài giảng gốc (`lecture_01` → `lecture_08`) |
