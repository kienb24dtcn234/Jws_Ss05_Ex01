1. URL dùng danh từ số nhiều
   Đúng, REST khuyến khích dùng danh từ số nhiều, không dùng động từ trong path.
   Ví dụ đúng (API sinh viên):
   ‎⁠/api/students⁠
   ‎⁠/api/students/123⁠
   Ví dụ sai:
   ‎⁠/api/getStudents⁠
   ‎⁠/api/createStudent⁠
2. Công dụng các HTTP method
   GET: Lấy dữ liệu (read), thường không có body.
   POST: Tạo mới tài nguyên, thường có body JSON.
   PUT: Cập nhật/toàn bộ thay thế 1 tài nguyên theo id, body là full object.
   PATCH: Cập nhật một phần vài field, body chỉ chứa field muốn đổi.
   DELETE: Xóa tài nguyên, thường không có body.
3. Khác nhau PUT vs PATCH
   Sản phẩm ban đầu:
   ‎⁠{ "id": 1, "name": "Bút bi", "price": 5000 }⁠
   PUT /products/1 với body ‎⁠{ "name": "Bút mực" }⁠:
   PUT là thay thế toàn bộ, nên nếu implement “chuẩn” sẽ làm mất giá cũ, có thể thành:
   ‎⁠{ "id": 1, "name": "Bút mực", "price": 0 }⁠ (hoặc null).
   PATCH /products/1 với body ‎⁠{ "name": "Bút mực" }⁠:
   PATCH chỉ đổi field gửi lên, các field khác giữ nguyên:
   ‎⁠{ "id": 1, "name": "Bút mực", "price": 5000 }⁠.
   => PUT: ghi đè toàn bộ resource. PATCH: cập nhật từng phần.
4. Status code
   200: Request OK, trả về dữ liệu (vd: GET sản phẩm thành công).
   201: Tạo mới thành công (vd: POST tạo sản phẩm mới).
   204: Thành công nhưng không có body trả về (vd: DELETE xóa sản phẩm).
   400: Dữ liệu client gửi sai / thiếu (vd: POST product nhưng ‎⁠price <= 0⁠).
   404: Không tìm thấy resource (vd: GET ‎⁠/api/products/999⁠ không tồn tại).
   500: Lỗi phía server (vd: bug code, ném exception không xử lý).

