# Hướng dẫn tạo và phát triển website roadmap

## Mục tiêu

Tạo website tiếng Việt giúp người mới học piano nhạc nhẹ thấy thứ tự học, mở từng chủ đề để đọc kiến thức, ứng dụng, bài tập, tự kiểm tra và nguồn. Nội dung roadmap phải tách khỏi giao diện để nạp được roadmap khác bằng JSON. Không sao chép thương hiệu hoặc giao diện của website khác.

## Chạy dự án

Trong thư mục dự án chạy:

```bash
python3 -m http.server 8000 --directory dist
```

Mở `http://localhost:8000` trong trình duyệt. Giữ cửa sổ lệnh đang chạy, nhấn Ctrl+C để dừng. Không mở trực tiếp index.html qua file:// vì ứng dụng tải roadmap.json bằng fetch.

## Cấu trúc

- `dist/index.html`: cấu trúc giao diện.
- `dist/style.css`: kiểu trình bày, bao gồm bố cục màn hình nhỏ.
- `dist/app.js`: hiển thị, lọc, bảng chi tiết, kiểm tra dữ liệu nhập và lưu tiến độ.
- `dist/roadmap.json`: nội dung mẫu piano.
- `dist/roadmap.schema.json`: cấu trúc JSON Schema phiên bản 1.0.
- `HUONG_DAN_AI_TAO_FILE_ROADMAP.md`: hướng dẫn AI tạo dữ liệu theo schema.
- `make_data.py`: script tạo dữ liệu piano mẫu; chạy trong thư mục dự án. Khi đã chỉnh `roadmap.json` bằng tay, lưu ý script sẽ ghi đè file này.

## Xây tiếp hoặc tạo lại

1. Nghiên cứu và đối chiếu nguồn âm nhạc; ghi nguồn trực tiếp, tổ chức và ngày truy cập. Ghi rõ bài tập, thứ tự học và tiêu chí do người soạn tổng hợp; không bịa nguồn.
2. Tạo các stage, node, source và edge trong JSON theo schema. Quan hệ prerequisite hướng từ node cần biết trước đến node học sau; parallel là học song song. Không tạo chu trình tiên quyết.
3. Render dữ liệu bằng DOM và textContent, kiểm tra URL nguồn chỉ cho HTTP(S); không thực thi nội dung nhập dưới dạng mã hay HTML. Lưu tiến độ localStorage theo mã roadmap, thông báo khi nhập nội dung khác có cùng mã.
4. Tạo nút tìm kiếm, bộ lọc, bảng chi tiết, quan hệ, nguồn, trạng thái và nhập/xuất. Không ghi đè roadmap cũ khi file nhập không hợp lệ.
5. Dùng bố cục responsive, hỗ trợ bàn phím và thông tin không chỉ dựa vào màu. Tập trung vào khả năng đọc và thực hành.
6. Kiểm tra cú pháp JSON và schema, ID duy nhất, tham chiếu, chu trình, nhập file hợp lệ/không hợp lệ và dữ liệu roadmap thứ hai; kiểm tra thao tác, bàn phím và màn hình nhỏ trên trình duyệt. URL hợp lệ không chứng minh nguồn đúng hoặc còn hoạt động.

## Giới hạn phiên bản này

Roadmap piano được bố trí riêng theo tuyến chính và nhánh, trải dài theo trang; mũi tên thể hiện các kết nối chính, toàn bộ quan hệ nằm trong panel từng nút. Roadmap khác tự sắp theo tầng tiên quyết và có thể có đường giao nhau. Có nút thu phóng và cuộn ngang khi cần. Ứng dụng chưa hỗ trợ ảnh riêng trong dữ liệu roadmap. Tiến độ nằm trong trình duyệt, không đồng bộ giữa thiết bị. Những kiểm tra chưa thực hiện không được xem là đã đạt.
