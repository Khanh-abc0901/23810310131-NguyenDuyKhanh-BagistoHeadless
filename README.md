# 23810310131-NguyenDuyKhanh-BagistoHeadless
1. So sánh lưu lượng dữ liệu giữa REST API và GraphQL
Trong bài làm của em, GraphQL giúp giảm payload tốt hơn REST API. Với REST API, khi gọi lấy danh sách sản phẩm thì thường server trả về nhiều trường dữ liệu hơn nhu cầu hiển thị thực tế, kể cả các trường frontend không dùng đến. Còn với GraphQL, em chỉ khai báo đúng các trường cần lấy như id, name, price, description, nên dữ liệu trả về gọn hơn. Nhờ đó, frontend nhận ít dữ liệu hơn, giảm băng thông truyền tải, dễ tối ưu hiệu năng và tránh lấy dư thông tin không cần thiết.

2. Nếu muốn thay đổi giá sản phẩm thì dùng Query hay Mutation?
Nếu muốn thay đổi giá của một sản phẩm qua Headless API, em sẽ dùng Mutation. Lý do là Query chỉ dùng để lấy dữ liệu và không làm thay đổi dữ liệu trên hệ thống. Trong khi đó, Mutation được dùng cho các thao tác thêm, sửa, xóa dữ liệu. Việc cập nhật giá sản phẩm là một hành động làm thay đổi trạng thái dữ liệu trong cơ sở dữ liệu, nên bắt buộc phải dùng Mutation thay vì Query.

https://github.com/user-attachments/assets/2dcc1560-c2bd-4496-9b41-79660e464943
<img width="1920" height="1080" alt="Screenshot 2026-04-03 203239" src="https://github.com/user-attachments/assets/cd8f8d05-47d9-4bbe-9b27-8ec248dd271f" />

<img width="1902" height="898" alt="Screenshot 2026-04-03 175921" src="https://github.com/user-attachments/assets/7550ed31-71aa-4383-9a76-8104b3cc1196" />
<img width="1920" height="1028" alt="Screenshot 2026-04-03 203353" src="https://github.com/user-attachments/assets/a052361d-8aa7-49ae-b3fe-9e80ca7dde32" />
<img width="1916" height="967" alt="Screenshot 2026-04-03 203630" src="https://github.com/user-attachments/assets/24af013c-111d-4b6b-8a39-a19f2d50abf6" />
<img width="1915" height="970" alt="Screenshot 2026-04-03 204203" src="https://github.com/user-attachments/assets/83f77442-ec45-4aa2-a0a9-7705f0cbce0e" />
<img width="1918" height="1023" alt="Screenshot 2026-04-03 205713" src="https://github.com/user-attachments/assets/65e98b30-8b30-4f67-9dd8-bc684f37a5a4" />
