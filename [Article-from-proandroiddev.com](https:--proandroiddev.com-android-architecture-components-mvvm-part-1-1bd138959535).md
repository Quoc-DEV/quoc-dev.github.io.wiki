### [Article](https://proandroiddev.com/android-architecture-components-mvvm-part-1-1bd138959535)

### **The problem**
Tất cả những khía cạnh của article này đều dựa trên những diễn giải từ `Google`.

The mvvm-live architecture by the google example dựa trên một kết nối trực tiếp giữa the view-model and các views riêng biệt sử dụng data binding. Mỗi 1 view riêng biệt là sự ràng buộc hai chiều to an observable property or LiveData within the view-model. The view-model sau đó communicates with the model thường được đại diện bởi use-cases and repositories.

The benefits of this architecture là bất kỳ thành phần nào trên màn hình cũng có thể giữ lại trạng thái trước đó khi rebinding đến một view-model đang sử dụng! 

Một vấn đề với mô hình này là the view-model rất lộn xộn với vô số view phụ thuộc, vd có `textview` and `imageView` đều observe a field `mTitle, mIcon` nhưng nó có thể thay đổi nếu có 1 `edittext`. Bên dưới sẽ giúp giải quyết cũng như tận dụng tốt nhất of ViewModel and LiveData.

### **The rules**
1. A view chỉ quan sát mộ observable (i.e. LiveData) trong the view-model.
2. A view-model can quan sát nhiều sources (i.e. LiveData , LocationProvider, use-cases, etc.)
3 .All view tương tác are calls to the view-model.



 
