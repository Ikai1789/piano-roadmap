# Piano Roadmap

Một website tương tác tiếng Việt để học piano nhạc nhẹ: theo dõi các kiến thức nền tảng, xem quan hệ giữa các chủ đề và lựa chọn nhánh đệm hát hoặc piano solo.

## Chạy trên máy

Yêu cầu Python 3. Trong thư mục dự án, chạy:

```bash
python3 -m http.server 8000 --directory dist
```

Mở `http://localhost:8000` trong trình duyệt. Để dừng máy chủ, nhấn `Ctrl+C`. Dùng HTTP thay vì mở trực tiếp file `index.html`, vì ứng dụng tải dữ liệu JSON riêng.

## Sử dụng

- Bấm một nút trên sơ đồ để xem nội dung, bài tập gợi ý, quan hệ kiến thức và nguồn.
- Dùng tìm kiếm, bộ lọc và các nút thu phóng; phần sáng là những nút khớp bộ lọc.
- Chọn trạng thái học cho mỗi nút. Tiến độ lưu bằng localStorage trên trình duyệt, theo mã roadmap; không tự đồng bộ giữa thiết bị. Có nút xóa tiến độ của roadmap hiện tại.
- Nhập hoặc xuất roadmap JSON. File nhập được xử lý trong trình duyệt. Khi file cùng mã nhưng nội dung khác, ứng dụng hỏi trước khi giữ tiến độ hiện có.

## Dữ liệu và phát triển

Roadmap mẫu: `dist/roadmap.json`. Định dạng: `dist/roadmap.schema.json`. Hướng dẫn tạo website và mở rộng: `HUONG_DAN_TAO_WEBSITE.md`; hướng dẫn tạo roadmap bằng AI: `HUONG_DAN_AI_TAO_FILE_ROADMAP.md`.

Ứng dụng kiểm tra các trường cơ bản, ID, tham chiếu, URL và chu trình tiên quyết. Kiểm tra URL chỉ xác nhận định dạng, không xác nhận nội dung nguồn hoặc trang còn truy cập được. Không đưa thông tin nhạy cảm vào file roadmap.

Một số đường trên sơ đồ piano là các kết nối chính; xem toàn bộ quan hệ trong bảng chi tiết từng nút. Với roadmap khác, bố cục được tạo tự động và đường nối có thể giao nhau. Dữ liệu ảnh riêng chưa được hỗ trợ. Nội dung học là bản tổng hợp, bài tập là gợi ý và không thay thế phản hồi trực tiếp từ giáo viên.

## Giấy phép

Mã nguồn và nội dung do người đóng góp tạo trong dự án này được chia sẻ theo [MIT](LICENSE). Các nguồn và trang bên thứ ba được liên kết từ roadmap giữ bản quyền và điều kiện sử dụng riêng; giấy phép MIT của dự án không cấp quyền đối với chúng.
