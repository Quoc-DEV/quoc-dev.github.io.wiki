#### **SOLID** là một thuật ngữ ghi nhớ giúp xác định năm nguyên tắc cơ bản thiết kế hướng đối tượng.

1. **Single Responsibility Principle**
2. **Open-Closed Principle**
3. **Liskov Substitution Principle**
4. **Interface Segregation Principle**
5. **Dependency Inversion Principle**

## **Single Responsibility Principle**

`“A class should have one, and only one, reason to change.”`
 
> Ý tưởng đằng sau nguyên tắc này là thiết kế **1 class** chỉ có **1 trách nhiệm** hoặc những method khác nhau chỉ có 1 chức năng duy nhất. Theo nguyên tắc này, một method không nên làm nhiều hơn một nhiệm vụ tại một thời điểm. Mỗi function chỉ được bổ nhiệm một nhiệm vụ duy nhất.

#### VD thực tế:
1. 

# **Open-Closed Principle**

`“Software entities (classes, modules, functions, etc) should be open for extension, but closed for modification.”`

> Nguyên tắc này nói rằng khi chúng ta phải thiết kế modules, classes, and functions của chúng ta theo cách mà khi một chức năng mới là cần thiết implement, chúng ta không nên sửa đổi code hiện tại của chúng ta mà thay vào đó viết code mới mà sử dụng code hiện có.

#### VD thực tiễn:
1. Trước khi nói về lập trình, hãy cùng phân tích một vật dụng được thiết kế chuẩn theo Nguyên lý Đóng Mở: khẩu súng. Để bắn được xa hơn, ta có thể gắn thêm ống ngắm; để không gây tiếng động, ta có thể gắn nòng giảm thanh; để tăng số lượng đạn, ta có thể gắn thêm băng đạn phụ; khi cần cận chiến ta có thể gắn lưỡi lê vào luôn.

Dễ thấy, khẩu súng được thiết kế để ta dễ dàng mở rộng tính năng mà không cần phải mổ xẻ tháo lắp các bộ phận bên trong (source code) của nó. Một module phù hợp OCP cũng nên được thiết kế như vậy.

#### VD code Android
1. a RecyclerView and its adapter.

## **Liskov Substitution Principle**

`“Child classes should never break the parent class' type definitions.”`

> Theo nguyên tắc này, một subclass sẽ override các methods của parent class's theo cách mà không phá vỡ chức năng theo quan điểm của khách hàng.

> Theo nguyên tắc này, nếu một class đang mở rộng một class khác, chức năng của child class không nên xung đột với chức năng của cha mẹ.

#### VD thực tiễn:
1. Hơi khó hiểu? Không sao, lúc mới đọc mình cũng vậy. Hãy tưởng tượng bạn có 1 class cha tên Vịt. Các class VịtBầu, VịtXiêm có thể kế thừa class này, chương trình chạy bình thường. Tuy nhiên nếu ta viết class VịtChạyPin, cần pin mới chạy được. Khi class này kế thừa class Vịt, vì không có pin không chạy được, sẽ gây lỗi. Đó là 1 trường hợp vi phạm nguyên lý này.


# **Interface Segregation Principle**

`“No client should be forced to depend on methods it does not use.”`

> Theo nguyên tắc này, nếu một giao diện có quá nhiều phương pháp, thì chúng ta cần chia giao diện thành các giao diện nhỏ hơn với ít phương pháp hơn.

# **Dependency Inversion Principle**

`“Các module cấp cao không nên phụ thuộc vào các modules cấp thấp. Cả 2 nên phụ thuộc vào abstraction.”`

`“Interface (abstraction) không nên phụ thuộc vào chi tiết, mà ngược lại. ( Các class giao tiếp với nhau thông qua interface, không phải thông qua implementation.)”`

#### VD thực tiễn:
1. Nguyên lý này khá lắt léo, mình sẽ lấy ví dụ thực tế. Chúng ta đều biết 2 loại đèn: đèn tròn và đèn huỳnh quang. Chúng cùng có đuôi tròn, do đó ta có thể thay thế đèn tròn bằng đèn huỳnh quanh cho nhau 1 cách dễ dàng.
Ở đây, interface chính là đuôi tròn, implementation là bóng đèn tròn và bóng đèn huỳnh quang. Ta có thể swap dễ dàng giữa 2 loại bóng vì ổ điện chỉ quan tâm tới interface (đuôi tròn), không quan tâm tới implementation.





#### Tổng Kết
**Lợi ích:**
* code trong sáng hơn, rõ ràng hơn, các module hệ thống tách bạch hơn, phần mềm sẽ dễ dàng kiểm thử, bảo trì và mở rộng hơn.

**hạn chế**
* làm code của ta dài hơn, đòi hỏi nhiều công sức của lập trình viên hơn khi thiết kế, lập trình viên mới đọc code tốn thời gian hơn, code của ta sẽ khó theo vết hơn nếu có quá nhiều abtractions, … Chung quy lại, SOLID cũng chỉ là một guideline, nó không phải là thuốc tiên, cần cân nhắc kĩ trước khi sử dụng.



