# EDUTEST PRO — Hệ Thống Thi Thử & Ôn Luyện Trực Tuyến

Ứng dụng web thi thử & ôn luyện trực tuyến chuẩn cấu trúc GDPT 2018–2025 (Trắc nghiệm 4 lựa chọn, Đúng/Sai 4 ý, Trả lời ngắn, Tự luận), hỗ trợ công thức Toán - Lý - Hóa (Word Equation, MathType, MathML, LaTeX, Unicode) và đồng bộ điểm tự động về Google Sheets.

## Danh sách tệp triển khai lên GitHub Pages
- `index.html`: Toàn bộ giao diện & hệ thống thi thử (chạy trực tiếp không cần backend).
- `.nojekyll`: Tối ưu hóa GitHub Pages để phục vụ tệp tĩnh trực tiếp.
- `404.html`: Tự động chuyển hướng về trang chủ khi truy cập sai đường dẫn.
- `exams.json` *(tùy chọn)*: File ngân hàng đề do giáo viên xuất từ mục **Giáo viên ➔ ☁️ Tải exams.json**; khi đặt cùng cấp với `index.html` trên GitHub, toàn bộ học sinh sẽ tự động nhận được đề mới nhất.

---

## Hướng dẫn đưa lên GitHub Pages (Chi tiết từng bước)

### Bước 1: Tạo Repository trên GitHub
1. Đăng nhập [GitHub](https://github.com) và nhấn **New repository** (nút `+` ở góc trên bên phải).
2. Đặt tên Repository (ví dụ: `edutest-pro` hoặc `thi-thu-online`), chọn **Public**, rồi nhấn **Create repository**.

### Bước 2: Tải các tệp lên GitHub
1. Tại trang Repository vừa tạo, nhấn **uploading an existing file**.
2. Kéo thả toàn bộ các tệp trong thư mục dự án (`index.html`, `.nojekyll`, `404.html`, `README.md`, và `exams.json` nếu có) vào khung tải lên.
3. Nhấn **Commit changes**.

### Bước 3: Bật GitHub Pages để lấy Link Online
1. Vào tab **Settings** của Repository ➔ chọn mục **Pages** ở thanh bên trái.
2. Tại mục **Build and deployment** ➔ **Source**, chọn **Deploy from a branch**.
3. Tại mục **Branch**, chọn nhánh `main` và thư mục `/ (root)` ➔ nhấn **Save**.
4. Chờ khoảng 1–2 phút rồi tải lại trang: GitHub sẽ hiển thị đường dẫn website của bạn dạng:
   `https://<ten-tai-khoan>.github.io/<ten-repository>/`

---

## Hướng dẫn Giáo viên chia sẻ đề cho Học sinh

1. **Cách 1 — Gửi link kèm đề trực tiếp (Nhanh nhất cho 1 đề):**
   - Vào tab **👨‍🏫 Giáo viên** ➔ chọn đề cần giao ➔ bấm **🔗 Copy Link đề này cho HS**.
   - Gửi link qua Zalo / Messenger / Google Classroom. Học sinh mở link là làm bài ngay, mục Giáo viên được tự động ẩn.
2. **Cách 2 — Cập nhật cả ngân hàng đề lên GitHub (`exams.json`):**
   - Trong tab **👨‍🏫 Giáo viên**, sau khi soạn/nhập đề từ Word, bấm **☁️ Tải exams.json (Đưa lên GitHub)**.
   - Tải tệp `exams.json` lên Repository GitHub (cùng thư mục với `index.html`).
   - Gửi link phòng thi cho học sinh: `https://<ten-tai-khoan>.github.io/<ten-repository>/?mode=student` (hoặc bấm **🎓 Copy Link Phòng thi HS**).
