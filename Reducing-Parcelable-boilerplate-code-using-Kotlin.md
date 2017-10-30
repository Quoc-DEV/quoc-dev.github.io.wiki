> Việc sử dụng **Parcelable** và maintaining vẫn gây ra không ít đau đớn cho các Android developers. Chắc chắn, Android Studio automatically generate most of the boilerplate code, nhưng phần lớn nó doesn’t work for all các type và phần lớn quan trọng. The result là khá rườm rà và lộn xộn của classes, làm giảm khả năng readability.

### About Parcelable libraries

Annotation processor libraries like [PaperParcel](https://grandstaish.github.io/paperparcel/) are able to automatically generate Parcelable implementations và loại bỏ 1 số mã boilerplate code. Nó là rất tốt, nhưng tôi không muốn sử dụng giải pháp này because **I like to have full control over the serialization process**. 

> VD những thư viện này đi kèm với những hạn chế sau:

* Most of these libraries sử dụng kiểu tuần tự như `Enum<T>` or `BigDecimal` using `Parcel.writeSerializable()` or chuyển chúng sang `Strings` which is not the fastest implementation cũng không phải cách gọn nhẹ. Some provide support for **non-Parcelable** types thông qua custom adapter nhưng bạn vẫn phải chỉ định lớp adapter ở những nơi bạn muốn sử dụng nó.

* Các thư viện thường tuần tự hoá **Parcelable** inside **Parcelable classes** using `Parcel.writeParcelable()` ít hiệu quả hơn sử dụng `Parcel.writeTypedObject()` when cụ thể 1 type is known. Điều này là do `Parcel.readParcelable ()` lần đầu tiên đọc tên toàn bộ lớp để lấy các thông tin tương ứng từ phản chiếu `Parcelable.Creator` while `Parcelable.readTypedObject()` sử dụng trực tiếp provided từ `Parcelable.Creator`.

* In some cases, I want the `Parcelable.Creator` hoạt động like a **factory method** xác định cụ thể which sub-type will be created. Again, this is more hiệu quả than using `Parcel.readParcelable()`. I can’t do this if the `Parcelable.Creator` is generated automatically.

* I like classes con tái sử dụng **Parcelable** code from their parent to avoid dư thừa. This is not what most libraries do.

* Finally, almost all libraries đều làm tăng số lượng methods of your APK file, because they đóng gói nhỏ into your app and generate a few method bổ sung for each **Parcelable class.**

> If you want to learn more about **Parcelable libraries** and their differences, I recommend this [excellent article](http://blog.bradcampbell.nz/a-comparison-of-parcelable-boilerplate-libraries/) from Brad Campbell.



