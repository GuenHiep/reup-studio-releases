# Reup Studio — Công cụ Dịch, Lồng Tiếng AI & Dựng Video Tự Động

**Reup Studio** là ứng dụng desktop gọn nhẹ cho **Windows 10/11**, gom toàn bộ quy trình **che/thay logo → làm mờ & dịch phụ đề → lồng tiếng AI → chỉnh sửa video** vào **1 giao diện duy nhất** và xuất file chỉ trong **1 lần render FFmpeg** (hỗ trợ tăng tốc GPU NVIDIA NVENC & chạy tốt cả trên máy văn phòng không card rời).

---

## 📥 Tải về & Cài đặt (Không cần cài Python)

1. Vào **[bản phát hành mới nhất](../../releases/latest)** và tải bộ cài **`ReupStudio-Setup-v<phiên-bản>-win64.exe`**.
2. Mở bộ cài và làm theo hướng dẫn. Bộ cài đặt ứng dụng cho tài khoản Windows hiện tại.
3. Mở **Reup Studio** từ menu Start.

Bản ZIP v1.0.1 vẫn có trên trang phát hành để phục vụ cập nhật trong ứng dụng từ các bản portable cũ.

> **Yêu cầu hệ thống:** Windows 10/11 (64-bit), RAM từ 8 GB trở lên, có kết nối mạng (không bắt buộc card đồ họa rời).

---

## ⚡ Cấu hình tăng tốc miễn phí (Khuyên dùng)

Bấm nút **`⚡ Tăng tốc AI`** ở góc trên bên phải ứng dụng để dán khóa miễn phí (chỉ cần làm 1 lần):
- **Groq API Key** *(miễn phí tại [console.groq.com](https://console.groq.com))*: Tách lời thoại tự động siêu nhanh (~5 giây cho video 2 phút, ~25 giây cho video 2 tiếng).
- **Gemini API Key** *(miễn phí tại [aistudio.google.com/apikey](https://aistudio.google.com/apikey))*: Dùng cho dịch phụ đề mượt theo ngữ cảnh và chế độ lồng tiếng giàu cảm xúc **Gemini 3.8 Flash TTS (0% GPU)**.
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
  - **`Gemini 3.8 Flash TTS (Cloud cảm xúc - 0% GPU)`**: Tích hợp **Đạo diễn AI** nghe trực tiếp audio gốc để phân vai chuẩn **6 giọng nhân vật riêng biệt** (Nam trầm/trẻ, Nữ dịu dàng/đanh đá...) + cảm xúc từng câu, không cần card rời *(cần dán Gemini API Key)*.
  - **`Giọng đọc nhanh (Edge-TTS - Miễn phí 0% GPU)`**: Miễn phí 100%, không giới hạn, hỗ trợ nút **`🔊 Nghe thử`** và rất phù hợp cho video dài.
- **Cập nhật**: Ứng dụng kiểm tra phiên bản mới trên GitHub khi khởi động. Nếu thông báo cập nhật mở trang phát hành, tải và chạy bộ cài mới để cập nhật.
- Chỉnh thanh âm lượng **Âm nền gốc / Giọng lồng / Nhạc nền** phía dưới khung timeline.

### Bước 4: Chỉnh sửa nhanh & Xuất video
- Dùng thanh chỉnh sửa ngay dưới video để:
  - **✂️ Cắt đoạn**: kéo 2 mép xanh trên thanh timeline hoặc bấm **Đặt đầu / Đặt cuối**.
  - **⚡ Dựng nhanh**: bấm 1 chạm để bật **Lật ngang + Phóng to 106% + Tốc độ 1.05×**.
  - **🎬 Hook mở đầu**: tua tới cảnh cao trào → bấm **`Lấy mốc này`** → chọn `2–5 giây` để tự cắt đoạn cao trào ghép lên đầu video.
  - **🎨 Màu sắc**: chọn nhanh preset (*Rực rỡ, Điện ảnh, Ấm áp, Đen trắng*) hoặc kéo sáng/tương phản/độ màu.
- Bấm **`Xuất video`**. Khi xuất xong, video sẽ tự mở ngay trong tab **`✅ Xem kết quả`** — bạn có thể xem luôn và bấm **`✏️ Sửa tiếp`** nếu muốn tinh chỉnh thêm.

---

## 📂 Nơi lưu kết quả
- Mặc định mỗi video xuất ra được gom gọn vào 1 thư mục con theo tên file + ngôn ngữ trong thư mục `output/` (chứa cả `.mp4` và `.srt`, ví dụ `output/Episode_46_Italian/`). Bạn có thể đổi thư mục lưu bằng nút **`📁 Lưu vào`** trên thanh trên cùng.
