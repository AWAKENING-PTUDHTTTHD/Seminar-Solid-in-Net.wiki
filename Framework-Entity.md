### ADO.NET Entity Framework là một nền tảng được sử dụng để làm việc với database thông qua cơ chế ánh xạ Object/Relational Mapping (ORM). Nhờ đó, bạn có thể truy vấn, thao tác với database gián tiếp thông qua các đối tượng lập trình.

Kiến trúc của Entity Framework được minh họa như sau: ![entity](https://github.com/AWAKENING-PTUDHTTTHD/Seminar-Solid-in-Net/blob/master/Images/entity.png?raw=true)

* Object Services là các class tự động sinh ra tương ứng với mô hình dữ liệu
* EntityClient Data Provider là một data provider mới của ADO.NET dùng để truy xuất đến database. Được xây dựng bên trên các * ADO.NET data provider cơ bản, EntityClient không truy xuất trực tiếp dữ liệu mà thông qua các data provider khác dựa vào các thông tin dữ liệu từ Entity Data Model.

Nguồn : https://yinyangit.wordpress.com/2011/11/24/tong-quan-ve-kien-truc-entity-framework/
