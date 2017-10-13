### ASP.NET MVC là gì?
 
Asp.Net MVC là một Framework sử dụng .Net Framework cho việc phát triển ứng dụng web động, trước khi Asp.Net MVC ra đời, lập trình viên sử dụng công nghệ Asp.Net Web Form trên nền tảng .Net Framework để phát triển ứng dụng Web động.

Asp.Net MVC phát triển trên mẫu thiết kế chuẩn MVC, cho phép người sử dụng phát triển các ứng dụng phần mềm. MVC (cụm từ viết tắt của Model-View-Controller) là tên một mẫu phát triển ứng dụng, phương pháp này chia nhỏ một ứng dụng thành ba thành phần để cài đặt, mỗi thành phần đóng một vai trò khác nhau và ảnh hưởng lẫn nhau, đó là models, views, và controllers.

Mô tả mô hình thiết kế MVC: ![mvc](https://github.com/AWAKENING-PTUDHTTTHD/Seminar-Solid-in-Net/blob/master/Images/mvc.png?raw=true)


* Model: cấu trúc dữ liệu theo cách tin cậy và chuẩn bị dữ liệu theo lệnh của controller
* View: Hiển thị dữ liệu cho người dùng theo cách dễ hiểu dựa trên hành động của người dùng.
* Controller: Nhận lệnh từ người dùng, gửi lệnh đến cho Model để cập nhập dữ liệu, truyền lệnh đến View để cập nhập giao diện hiển thị.

Khi sử dụng mô hình này, yêu cầu người dùng sẽ được chuyển đến (routed) một Controller, Controller này có trách nhiệm làm việc với Model để thực hiện các hành động của người dùng và có thể lấy kết quả của các câu truy vấn. Controller sẽ chọn View tương ứng để hiển thị cho người dùng, và cung cấp cho cho nó với bất kỳ dữ liệu của Model mà nó đòi hỏi.

### Lợi ích khi xây dựng ứng dụng web dựa trên mô hình MVC

Nền tảng ASP.NET MVC mang lại những lợi ích sau:

* Dễ dàng quản lý sự phức tạp của ứng dụng bằng cách chia ứng dụng thành ba thành phần model, view, controller
* Hỗ trợ tốt hơn cho mô hình phát triển ứng dụng hướng kiểm thử (TDD)
* Hỗ trợ tốt cho các ứng dụng được xây dựng bởi những đội có nhiều lập trình viên và thiết kế mà vẫn quản lý được tính năng của ứng dụng

Nhược điểm: Không thích hợp cho dự án nhỏ do bạn sẽ phải tốn nhiều thời gian cho quá trình phát triển theo mô hình MVC.
 
Nguồn:

https://techmaster.vn/posts/33728/aspnet-mvc-la-gi-and-tai-sao-ban-nen-su-dung-no

http://nguyenit.net/asp-net-core/mo-hinh-mvc/
