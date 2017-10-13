### SOLID: là 5 nguyên tắc cơ bản, giúp xây dựng một kiến trúc phần mềm tốt. Bạn có thể thấy tất cả các design pattern đều dựa trên các nguyên tắc này. SOLID được ghép lại từ 5 chữ viết tắt đầu tiên của 5 nguyên tắc này:

1. S is single responsibility principle (SRP) 
2. O stands for open closed principle (OCP)
3. L Liskov substitution principle (LSP)
4. I interface segregation principle (ISP)
5. D Dependency injection principle (DIP)

Qua việc tìm hiểu, có thể đúc kết được KHÁI NIỆM KHÁI QUÁT và LỢI ÍCH việc sử dụng 5 nguyên tắc SOLID:

SOLID: có 5 nguyên tắc, giúp cho việc xây dựng kiến trúc phần mềm được tốt hơn, cụ thể là giúp viết code độc lập, giảm sự phụ thuộc giữa các module, giúp nâng cao hiệu quả trong việc bảo trì, tránh nhiều rủi ro hơn.

S: SRP single responsibility principle - 1 class chỉ nên đảm nhận 1 trách nhiệm

O: OCP open closed principle - khuyến khích mở rộng nhưng tránh việc chỉnh sửa

L: LSP liskov substitution principle - class con ko nên phá vỡ các định nghĩa và hành vi của class cha

I: ISP interface segregation principle - bất cứ 1 client nào cũng ko nên triển khai 1 interface ko phù hợp vs nó

D: DIP dependency inversion principle - ko nên viết code gắn chặt vs nhau (ko nên viết 1 class phụ thuộc vào class khác, nên viết 1 class ít phụ thuộc nhất có thể)

Có 3 loại DI để giảm sự phụ thuộc: contructor injection, property injection, method injection

Tham khảo từ: https://tedu.com.vn/design-pattern/nguyen-tac-solid-va-vi-du-trong-c-49.html




