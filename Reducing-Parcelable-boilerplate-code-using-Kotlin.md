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

### Kotlin for Parcelables

Xem xét the following example class written in Kotlin.

```Kotlin
class Person(val name: String, val age: Int)
```
By using the built-in Android Studio contextual action to generate a Parcelable implementation automatically, we get the following code:

```Kotlin
class Person(val name: String, val age: Int) : Parcelable {

    constructor(parcel: Parcel) : this(
            parcel.readString(),
            parcel.readInt())

    override fun writeToParcel(parcel: Parcel, flags: Int) {
        parcel.writeString(name)
        parcel.writeInt(age)
    }

    override fun describeContents(): Int {
        return 0
    }

    companion object CREATOR : Parcelable.Creator<Person> {
        override fun createFromParcel(parcel: Parcel): Person {
            return Person(parcel)
        }

        override fun newArray(size: Int): Array<Person?> {
            return arrayOfNulls(size)
        }
    }
}
```

**The result is 25 lines long.**

### Cleaning up the generated code

While the code quality is hợp lệ, bạn cần chú ý the `CREATOR` static field has been implemented as the companion object of that class. Về mặt technically working, but since a class is only allowed to have a single companion object, it means you’ll have to add your class custom fields (like constants) directly into that CREATOR object:

```Kotlin
companion object CREATOR : Parcelable.Creator<Person> {
    val DEFAULT = Person("James", 40)

    override fun createFromParcel(parcel: Parcel): Person {
        return Person(parcel)
    }

    override fun newArray(size: Int): Array<Person?> {
        return arrayOfNulls(size)
    }
}
```
Ngoài ra, the `CREATOR` methods will be lộ ra các members of the **Person class**, ảnh hưởng đến API. Điều này làm cho ta cảm thấy không đúng and gây hại readability. Vì vậy probably want to change the code to the recommended pattern which is to move the **CREATOR** field inside the companion object, and annotate it with `@JvmField` so it will be compiled to a static Java field:

```Kotlin
companion object {
    @JvmField val CREATOR = object : Parcelable.Creator<Person> {
        override fun createFromParcel(parcel: Parcel): Person {
            return Person(parcel)
        }

        override fun newArray(size: Int): Array<Person?> {
            return arrayOfNulls(size)
        }
    }
}
```

We can also make the code a bit shorter by using **[single-expression functions](https://kotlinlang.org/docs/reference/functions.html#single-expression-functions)**.

Finally, I like to use [named arguments](https://kotlinlang.org/docs/reference/functions.html#named-arguments) for more rõ ràng hơn when calling the **primary constructor ** from the Parcel secondary constructor and make this constructor **private** or **protected** since only the **CREATOR** and **child classes** will gọi it.

We end up with the class looking like this:

```Kotlin
class Person(val name: String, val age: Int) : Parcelable {

    private constructor(p: Parcel) : this(
            name = p.readString(),
            age = p.readInt())

    override fun writeToParcel(dest: Parcel, flags: Int) {
        dest.writeString(name)
        dest.writeInt(age)
    }

    override fun describeContents() = 0

    companion object {
        @JvmField val CREATOR = object : Parcelable.Creator<Person> {
            override fun createFromParcel(parcel: Parcel) = Person(parcel)

            override fun newArray(size: Int) = arrayOfNulls<Person>(size)
        }
    }
}
```
**It’s now 21 lines long.**

### 1. A better interface




