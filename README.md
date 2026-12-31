# Chọn Ảnh Thánh Lễ (Photo Select)

Công cụ chọn ảnh thánh lễ cho Windows: lọc ảnh tối/cháy/mờ/trùng, gom nhóm theo đối tượng, tự đồng bộ giờ nhiều máy, xuất bản đăng (đặt tên, watermark, resize), hỗ trợ đăng Flickr và tự cập nhật OTA.

- Đơn vị: Ban Truyền Thông Giáo Phận Bà Rịa
- Tác giả: Tài Nguyễn
- Phiên bản mới nhất: xem `manifest.json` (ứng dụng tự kiểm tra khi mở)

Repo này chỉ chứa file phát hành, không chứa mã nguồn. File chương trình lưu dạng text mã hóa base64 trong `releases/` (kênh đẩy file text); ứng dụng tải về, giải mã và kiểm SHA-256 theo `manifest.json` trước khi cập nhật. Cài tay lần đầu: tải `photo-select.zip` được giao kèm, giải nén, chạy `photo-select.exe` (giữ `onnxruntime.dll` cùng thư mục).
