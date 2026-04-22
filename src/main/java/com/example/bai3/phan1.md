Phần 1: Phân tích kỹ thuật

Tại sao thiếu CascadeType.ALL lại gây ra lỗi TransientObjectException?

Trong Hibernate, một đối tượng mới tạo bằng lệnh new nhưng chưa được lưu vào DB 
gọi là Transient.

Khi bạn lưu Prescription (Cha) mà danh sách PrescriptionDetail (Con) 
cũng là các đối tượng mới, Hibernate sẽ không biết phải làm gì với đám "con" này.

Nếu không có Cascade, Hibernate yêu cầu bạn phải lưu từng cái "con" trước 
rồi mới lưu "cha". Thiếu nó sẽ dẫn đến lỗi vì "cha" đang tham chiếu đến những 
thực thể "lạ" chưa có trong DB. CascadeType.ALL giúp lệnh lưu/xóa từ "cha" tự động
lan truyền xuống tất cả các "con".

Tại sao nên dùng FetchType.LAZY cho danh sách chi tiết thuốc?

LAZY (Tải chậm): Chỉ khi nào bạn gọi getDetails() thì Hibernate mới truy 
vấn DB để lấy danh sách chi tiết.

Nếu dùng EAGER (Tải ngay), mỗi khi bạn tìm một đơn thuốc, Hibernate 
sẽ tự động lôi hết tất cả chi tiết ra dù bạn có cần hay không. Điều này gây
tốn bộ nhớ và làm chậm hệ thống (vấn đề n+1 query) khi danh sách chi tiết quá lớn.