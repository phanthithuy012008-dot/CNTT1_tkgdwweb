# Rà soát wireframe màn hình theo dõi đơn

**Bước 1: Liệt kê 4 lỗi thiết kế trong bản wireframe cũ**
-   Nền cam đậm lòe loẹt + chữ trắng _(Toàn màn hình)_ → Vi phạm quy chuẩn Low-Fidelity (chỉ dùng đen – trắng – xám) và gây nhiễu #1 Hiển thị trạng thái hệ thống**.
    
-   Tiêu đề `"Order Tracking"` (tiếng Anh) + thiếu nút Quay lại (`Back`)_(Thanh tiêu đề trên cùng)_ → Vi phạm #3 Quyền kiểm soát của người dùng (không có lối thoát rõ ràng về trang chủ) và quy chuẩn tiếng Việt thực tế.
    
-   Tiến trình đơn chỉ có chữ tĩnh `"Processing..."`_(Khu vực tiến trình)_ → Vi phạm #1 Hiển thị trạng thái hệ thống vì không rõ đang ở chặng nào trong 4 chặng và thiếu mốc thời gian còn lại.
    
-   Khối tài xế dùng `"Lorem Ipsum"`, nút Gọi/Nhắn `32 x 32 dp`, và nút Hủy đơn đỏ luôn bấm được sát nút Hỗ trợ _(Khối tài xế & đáy màn hình)_ → Vi phạm #5 Phòng ngừa lỗi,  quy tắc hủy đơn (từ chặng 2 _"Quán đang chuẩn bị món"_ phải khóa tự hủy) và **vùng chạm tối thiểu `48 x 48 dp`.

** Bước 2. Dựng Wireframe Low-Fidelity trên FigJam**  

-   Màu: Đen – trắng – xám, ảnh dùng `[IMG]`, chữ tiếng Việt thực tế.
    
-   Header:  `[← Quay lại]` + `Theo dõi đơn hàng`.
    
-   4 chặng: `1. Chờ quán xác nhận` → **`2. Quán đang chuẩn bị món (Còn 18 phút)`  _(đang chọn)_ → `3. Tài xế đang đến quán` → `4. Đang giao hàng`.
    
-   Tài xế:  `[IMG]` + tên thật + nút `Gọi điện` / `Nhắn tin` lớn hơn hoặc bằng `48x48 dp`.
    
-   Đáy màn hình: Khóa/làm mờ `Hủy đơn` (_"Quán đang nấu, không thể tự hủy"_) và đặt tách xa `Liên hệ hỗ trợ`.

[https://www.figma.com/board/GcMKIdWjXE8vITvPmpY4GS/HN-KS26-CNTT1_IT103_Session01_Ex04.?node-id=0-1&t=1Id1gXvqZAxRGEDh-1](https://www.figma.com/board/GcMKIdWjXE8vITvPmpY4GS/HN-KS26-CNTT1_IT103_Session01_Ex04.?node-id=0-1&t=1Id1gXvqZAxRGEDh-1)
    

### Bước 3: Phân biệt UI và UX

Việc khóa nút Hủy đơn khi quán đã nấu và đặt tách xa nút Liên hệ hỗ trợ thuộc phạm vi UX, vì đây là quyết định về luồng nghiệp vụ và phòng ngừa thao tác nhầm cho người dùng, còn UI chỉ thể hiện trạng thái mờ và khoảng cách trực quan trên giao diện.
