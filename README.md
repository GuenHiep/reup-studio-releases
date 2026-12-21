# Reup Studio — Công cụ Dịch, Lồng Tiếng AI & Dựng Video Tự Động

**Reup Studio** là ứng dụng desktop gọn nhẹ cho **Windows 10/11**, gom toàn bộ quy trình **che/thay logo → làm mờ & dịch phụ đề → lồng tiếng AI → chỉnh sửa video** vào **1 giao diện duy nhất** và xuất file chỉ trong **1 lần render FFmpeg** (hỗ trợ tăng tốc GPU NVIDIA NVENC & chạy tốt cả trên máy văn phòng không card rời).

---

## 📥 Tải về & Cài đặt (Không cần cài Python)

1. Vào **[bản phát hành mới nhất](../../releases/latest)** và tải bộ cài **`ReupStudio-Setup-v1.0.3-win64.exe`**.
2. Mở bộ cài và làm theo hướng dẫn. Bộ cài đặt ứng dụng cho tài khoản Windows hiện tại.
3. Mở **Reup Studio** từ menu Start.

Bản ZIP `ReupStudio-v1.0.3-win64.zip` vẫn có trên trang phát hành để phục vụ cập nhật trong ứng dụng từ các bản portable cũ.

> **Yêu cầu hệ thống:** Windows 10/11 (64-bit), RAM từ 8 GB trở lên, có kết nối mạng (không bắt buộc card đồ họa rời).

---

## ⚡ Cấu hình tăng tốc miễn phí (Khuyên dùng)

Bấm nút **`⚡ Tăng tốc AI`** ở góc trên bên phải ứng dụng để dán khóa miễn phí (chỉ cần làm 1 lần):
- **Groq API Key** *(miễn phí tại [console.groq.com](https://console.groq.com))*: Tách lời thoại tự động siêu nhanh (~5 giây cho video 2 phút, ~25 giây cho video 2 tiếng).
- **Gemini API Key** *(miễn phí tại [aistudio.google.com/apikey](https://aistudio.google.com/apikey))*: Có thể dán **nhiều key** (mỗi dòng 1 key để tự xoay vòng). Dùng cho dịch phụ đề mượt theo ngữ cảnh và chế độ lồng tiếng giàu cảm xúc **Gemini 3.8 Flash-Lite TTS (tiết kiệm 33%, 0% GPU)** hoặc **Flash TTS (Phòng thu)**.
- **Đăng nhập Gemini Web** *(tùy chọn)*: Nếu muốn dịch miễn phí không giới hạn qua Chrome, bấm nút **`🔑 Mở trình duyệt đăng nhập Gemini`** và đăng nhập Google 1 lần.

---

## 🎬 Hướng dẫn sử dụng nhanh (4 bước)

### Bước 1: Nạp video & Logo
- **Kéo thả trực tiếp** file Video (`.mp4`, `.mkv`, `.mov`), ảnh Logo (`.png`), file phụ đề (`.srt`) hoặc nhạc nền (`.mp3`) vào khung xem trước — hoặc bấm **`+ Chọn video`**.
- Bấm **`Quét tự động Logo & Phụ đề`** để app tự đóng khung vị trí logo cũ và dải phụ đề cũ.
- Tích **`Tự nhảy theo logo khi đổi góc`** nếu video nguồn có logo tự nhảy giữa góc trên-trái và dưới-phải.
- Có thể bấm **`+ Vùng che`** để thêm vùng làm mờ phụ nếu cần che nhiều watermark cùng lúc.

### Bước 2: Phụ đề & Dịch thuật
- Chọn ngôn ngữ đích (**Tiếng Anh, Tiếng Ý, Tiếng Việt, Pháp, Đức, Tây Ban Nha**).
- Tùy chỉnh **Font chữ, Cỡ chữ, Màu chữ, Màu viền** và xem trước trực tiếp trên khung video.
- Vùng làm mờ phụ đề cũ sẽ **tự động chỉ bật khi có lời thoại**, giữ nguyên độ nét cho các cảnh quay im lặng.

### Bước 3: Lồng tiếng
- Chọn **Chế độ lồng tiếng**:
  - **`Gemini 3.8 Flash-Lite TTS (Tiết kiệm 33% • 0% GPU)`** / **`Flash TTS (Phòng thu)`**: Tích hợp **Đạo diễn AI** nghe audio gốc theo từng lô (hỗ trợ cả phim dài) + nhận diện cao độ `pYIN` và tùy chọn **khóa 1 giọng Nam + 1 giọng Nữ xuyên suốt phim** để ổn định, không lẫn giọng; tự gộp câu cùng người nói, lưu cache audio trên máy, hỗ trợ xoay vòng nhiều API key và tự bù bằng Edge-TTS đúng giới tính nếu hết hạn mức ngày.
  - **`Giọng đọc nhanh (Edge-TTS - Miễn phí 0% GPU)`**: Miễn phí 100%, không giới hạn, hỗ trợ nút **`🔊 Nghe thử`** và rất phù hợp cho video dài.
- **Cập nhật**: Ứng dụng kiểm tra phiên bản mới trên GitHub khi khởi động. Nếu thông báo cập nhật mở trang phát hành, tải và chạy bộ cài mới để cập nhật.
- Chỉnh thanh âm lượng **Âm nền gốc / Giọng lồng / Nhạc nền** phía dưới khung timeline.

### Bước 4: Chỉnh sửa nhanh, Lưu Setting & Xuất video
- Dùng giao diện timeline phong cách **CapCut** ngay dưới video để:
  - **✂️ Cắt đoạn & Cắt gọn**: nhập số trơn tự hiểu là phút (vd `5` → `05:00`), bấm **`✂️ Cắt hẳn đoạn đã lược bỏ`** để bỏ hẳn phần thừa khỏi timeline (không ghi đè file gốc, có **`↩ Hoàn tác` / `Ctrl+Z`**).
  - **✨ Hiệu ứng, kiểu Lucas 4:3 & CTA**: 1 click **`🎬 Áp kiểu Lucas`** (nền `#0e1721`, thanh tiêu đề `PART` + Serif đậm, viền vàng `2px`, CTA vàng + mũi tên xanh), viền bo góc video, lớp phủ PNG/MP4, hộp nền phụ đề đa màu.
  - **💾 Lưu Setting & `⚡ Edit theo Setting`**: lưu cấu hình dùng lại cho hàng loạt video mới (tự quét lại logo & phụ đề đúng theo từng video).
  - **⚡ Dựng nhanh**: bấm 1 chạm để bật **Lật ngang + Phóng to 106% + Tốc độ 1.05×**.
  - **🎬 Hook mở đầu**: tua tới cảnh cao trào → bấm **`Lấy mốc này`** → chọn `2–5 giây` để tự cắt đoạn cao trào ghép lên đầu video.
  - **👁️ Xem trước** toàn bộ chỉnh sửa & lồng tiếng trước khi bấm **`Xuất video`**. Khi xuất xong, video tự mở ngay trong tab **`✅ Xem kết quả`** (chuẩn Facebook `SAR 1:1`, cân bằng âm lượng `-15 LUFS`) và có thể bấm nút **`output`** trên thanh trên cùng để mở thẳng thư mục kết quả.

---

## 📂 Nơi lưu kết quả
- Mặc định mỗi video xuất ra được gom gọn vào 1 thư mục con theo tên file + ngôn ngữ trong thư mục `output/` (chứa cả `.mp4` và `.srt`, ví dụ `output/Episode_46_Italian/`). Bạn có thể đổi thư mục lưu bằng nút **`📁 Lưu vào`** trên thanh trên cùng.
