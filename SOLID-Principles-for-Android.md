#### **SOLID** là một thuật ngữ ghi nhớ giúp xác định năm nguyên tắc cơ bản thiết kế hướng đối tượng.

1. **Single Responsibility Principle**
2. **Open-Closed Principle**
3. **Liskov Substitution Principle**
4. **Interface Segregation Principle**
5. **Dependency Inversion Principle**

### **Single Responsibility Principle**

`“A class should have one, and only one, reason to change.”`
 
> Ý tưởng đằng sau nguyên tắc này là thiết kế **1 class** chỉ có **1 trách nhiệm** hoặc những method khác nhau chỉ có 1 chức năng duy nhất. Theo nguyên tắc này, một method không nên làm nhiều hơn một nhiệm vụ tại một thời điểm. Mỗi function chỉ được bổ nhiệm một nhiệm vụ duy nhất.

### **Open-Closed Principle**

`“Software entities (classes, modules, functions, etc) should be open for extension, but closed for modification.”`

> Nguyên tắc này nói rằng khi chúng ta phải thiết kế modules, classes, and functions của chúng ta theo cách mà khi một chức năng mới là cần thiết implement, chúng ta không nên sửa đổi code hiện tại của chúng ta mà thay vào đó viết code mới mà sử dụng code hiện có.

### **Liskov Substitution Principle**

`“Child classes should never break the parent class' type definitions.”`

> Theo nguyên tắc này, một subclass sẽ override các methods của parent class's theo cách mà không phá vỡ chức năng theo quan điểm của khách hàng.

> Theo nguyên tắc này, nếu một class đang mở rộng một class khác, chức năng của child class không nên xung đột với chức năng của cha mẹ.

### **Interface Segregation Principle**

`“No client should be forced to depend on methods it does not use.”`

> Theo nguyên tắc này, nếu một giao diện có quá nhiều phương pháp, thì chúng ta cần chia giao diện thành các giao diện nhỏ hơn với ít phương pháp hơn.

### **Dependency Inversion Principle**

> Các module cấp cao không nên phụ thuộc vào các modules cấp thấp. Cả 2 nên phụ thuộc vào abstraction.

> Interface (abstraction) không nên phụ thuộc vào chi tiết, mà ngược lại. ( Các class giao tiếp với nhau thông qua interface, không phải thông qua implementation.)







