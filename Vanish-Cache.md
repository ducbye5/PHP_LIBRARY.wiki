### Khái niệm
Varnish là một ứng dụng mã nguồn mở (Open source) có tác dụng lưu lại bộ nhớ đệm của website bằng phương thức làm proxy trung gian giữa nội dung website gốc và trình duyệt, và Varnish sẽ tạo một bản cache ngoài frontend. Hãy hiểu đơn giản hơn là, mặc định các webserver sẽ sử dụng cổng 80 để gửi dữ liệu tới trình duyệt để người dùng đọc nó, nhưng khi sử dụng Varnish thì chúng ta sẽ muốn cho người dùng nhận các dữ liệu trong cache nên sẽ sử dụng Varnish làm cổng 80, còn dữ liệu website gốc sẽ được trả về một cổng nào đó mà Varnish sẽ nhận dữ liệu trực tiếp từ đó rồi lưu lại và gửi cho người dùng. Nhìn chung Varnish sẽ làm việc tương tự như việc sử dụng NGINX làm proxy cho Apache vậy nhưng Varnish là một ứng dụng cache nên sẽ làm việc đó tốt hơn và có tốc độ truy xuất tốt hơn.

### Các lệnh cơ bản
- Lệnh khởi động
    - service varnish start
    - service varnish restart
    - service varnish reload
- Lênh quản trị
    - varnishadm
    - help
- Log
    - varnishlog
    - varnishlog -w /var/log/varnish.log
- varnishstat : Lệnh varnishstat sẽ hiển thị các con số thống kê chi tiết trong quá trình xử lý cache của Varnish như có bao nhiêu trang đang được cache, tỷ lệ HIT và MISS của cache, số lần kết nối lỗi giữa frontend (Varnish) và backend server (Apache/NGINX/….)
- varnishhist : là một lệnh khá hay để bạn xem và đối chiếu giữa các lượt request đến cache (HIT) so với các lượt request trực tiếp vào backend server (MISS – khi chưa có cache)
- varnishtop: Lệnh này cũng dùng để xem thống kê dữ liệu request đến Varnish server và thường chúng ta sẽ sử dụng nó để làm các công việc như xem các request vào Varnish hoặc các trang được request vào backend server
    - varnishtop -i txurl : Hiển thị các trang được request vào backend server nhiều nhất (MISS)
    - varnishtop -i rxurl : Hiển thị các trang được request vào cache nhiều nhất (HIT)
    - varnishtop -i RxHeader -C -I ^User-Agent: Hiển thị các user agent truy cập vào cache nhiều nhất
    - varnishtop -i RxHeader -I Cookie: Xem các cookie được gửi từ trình duyệt nhiều nhất
    - varnishtop -i RxHeader -I '^Host:' : Xem địa chỉ host truy cập (bạn có thể hiểu là tên miền của website có cache)