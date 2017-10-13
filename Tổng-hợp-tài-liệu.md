## S.O.L.I.D PRINCIPLES 
* SOLID là 5 nguyên tắc cơ bản, giúp xây dựng một kiến trúc phần mềm tốt hơn.
* 5 nguyên tắc đó là:
  1. S is single responsibility principle (SRP) 
  2. O stands for open closed principle (OCP)
  3. L Liskov substitution principle (LSP)
  4. I interface segregation principle (ISP)
  5. D Dependency injection principle (DIP)

* Ý nghĩa mỗi nguyên tắc:

  ➤ Một class chỉ nên đảm nhận 1 trách nhiệm

  ➤ Khuyến khích mở rộng nhưng tránh việc chỉnh sửa

  ➤ Class con không nên phá vỡ các định nghĩa và hành vi của class cha

  ➤ Bất cứ 1 client nào cũng không nên triển khai 1 interface không phù hợp với nó

  ➤ Không nên viết code gắn chặt với nhau (không nên viết một class phụ thuộc vào class khác, nên viết một class ít phụ thuộc nhất có thể)

`Có 3 loại DI để giảm sự phụ thuộc: contructor injection, property injection, method injection`
* Qua đó, ta thấy S.O.L.I.D giúp cấu trúc phần mềm được tốt hơn, cụ thể là giúp viết code độc lập, giảm sự phụ thuộc giữa các module, giúp nâng cao hiệu quả trong việc bảo trì, tránh nhiều rủi ro hơn. 
## ENTITY FRAMEWORK
* Entity framework là một nền tảng được sử dụng để làm việc với database thông qua cơ chế ánh xạ Object/Relational Mapping (ORM). Nhờ đó, bạn có thể truy vấn, thao tác với database gián tiếp thông qua các đối tượng lập trình.
* Kiến trúc của Entity Framework được minh họa như sau: ![entity](https://github.com/AWAKENING-PTUDHTTTHD/Seminar-Solid-in-Net/blob/master/Images/entity.png?raw=true)

**Object Services:** là các class tự động sinh ra tương ứng với mô hình dữ liệu

**EntityClient Data Provider:** là một data provider mới của ADO.NET dùng để truy xuất đến database. Được xây dựng bên trên các ADO.NET data provider cơ bản, EntityClient không truy xuất trực tiếp dữ liệu mà thông qua các data provider khác dựa vào các thông tin dữ liệu từ Entity Data Model.
## ASP.NET MVC
* Asp.Net MVC là một Framework sử dụng .Net Framework cho việc phát triển ứng dụng web động, trước khi Asp.Net MVC ra đời, lập trình viên sử dụng công nghệ Asp.Net Web Form trên nền tảng .Net Framework để phát triển ứng dụng Web động.
* Asp.Net MVC phát triển trên mẫu thiết kế chuẩn MVC, cho phép người sử dụng phát triển các ứng dụng phần mềm. MVC (cụm từ viết tắt của Model-View-Controller) là tên một mẫu phát triển ứng dụng, phương pháp này chia nhỏ một ứng dụng thành ba thành phần để cài đặt, mỗi thành phần đóng một vai trò khác nhau và ảnh hưởng lẫn nhau, đó là models, views, và controllers.
* Mô hình thiết kế MVC: ![mvc](https://github.com/AWAKENING-PTUDHTTTHD/Seminar-Solid-in-Net/blob/master/Images/mvc.png?raw=true)

**Model:** cấu trúc dữ liệu theo cách tin cậy và chuẩn bị dữ liệu theo lệnh của controller.

**View:** Hiển thị dữ liệu cho người dùng theo cách dễ hiểu dựa trên hành động của người dùng.

**Controller:** Nhận lệnh từ người dùng, gửi lệnh đến cho Model để cập nhập dữ liệu, truyền lệnh đến View để cập nhập giao diện hiển thị.

`Khi sử dụng mô hình này, yêu cầu người dùng sẽ được chuyển đến (routed) một Controller, Controller này có trách nhiệm làm việc với Model để thực hiện các hành động của người dùng và có thể lấy kết quả của các câu truy vấn. Controller sẽ chọn View tương ứng để hiển thị cho người dùng, và cung cấp cho cho nó với bất kỳ dữ liệu của Model mà nó đòi hỏi.`
 
* Lợi ích khi xây dựng ứng dụng web dựa trên mô hình MVC
  * Dễ dàng quản lý sự phức tạp của ứng dụng bằng cách chia ứng dụng thành ba thành phần model, view, controller
  * Hỗ trợ tốt hơn cho mô hình phát triển ứng dụng hướng kiểm thử (TDD)
  * Hỗ trợ tốt cho các ứng dụng được xây dựng bởi những đội có nhiều lập trình viên và thiết kế mà vẫn quản lý được tính năng của ứng dụng
 
* Nhược điểm
  * Không thích hợp cho dự án nhỏ do bạn sẽ phải tốn nhiều thời gian cho quá trình phát triển theo mô hình MVC.
