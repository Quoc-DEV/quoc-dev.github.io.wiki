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

Like Java 8, Kotlin allows to add default implementations to interfaces. We can create an interface using this feature to provide the default implementation of the `describeContents()` method, which in 99.99% of cases should simply return 0 (and the cases where it should return another value are badly documented anyway). Now we không cần viết những method vô dụng đó lần nào nữa.

We’ll also override the signature of the writeToParcel() method to force its Parcel argument to be non-null, because it’s actually never null and you shouldn’t bother using the safe call operator on it.

```Kotlin
interface KParcelable : Parcelable {
    override fun describeContents() = 0
    override fun writeToParcel(dest: Parcel, flags: Int)
}
```
From now on, we’ll simply make our objects implement **KParcelable** instead of **Parcelable**.

### 2. A creator for Creators

It’s time to leverage one of the most powerful features of the Kotlin language: higher order inline functions. In this case, we will write a function that generates implementations of these `Parcelable.Creator` objects that always look the same.

```Kotlin
inline fun <reified T> parcelableCreator(
        crossinline create: (Parcel) -> T) =
        object : Parcelable.Creator<T> {
            override fun createFromParcel(source: Parcel) = create(source)
            override fun newArray(size: Int) = arrayOfNulls<T>(size)
        }
```

This is a modified version of the function provided by [Juan Ignacio Saravia](https://medium.com/@juanchosaravia) in his instructive [article](https://android.jlelse.eu/keddit-part-8-orientation-change-with-kotlin-parcelable-data-classes-f28136e8a6a8) about Parcelables in Kotlin.

Thanks to [reified generic type parameters](https://kotlinlang.org/docs/reference/inline-functions.html#reified-type-parameters), the `arrayOfNulls()` function is able to create an array of the proper concrete type at compile time. This would not have been possible to achieve in Java without using reflection at runtime.

`parcelableCreator()` takes a single argument: a function returning a new instance of the target class from a non-null Parcel. This argument can be a lambda, but it can also simply be a reference to a function like the class secondary constructor which takes a **Parcelable** as argument:

```Kotlin
companion object {
    @JvmField val CREATOR = parcelableCreator(::Person)
}
```
In addition, we can write a similar function to generate instances of `Parcelable.ClassLoaderCreator` for cases where we need access to the `ClassLoader`.

```Kotlin
inline fun <reified T> parcelableClassLoaderCreator(
        crossinline create: (Parcel, ClassLoader) -> T) =
        object : Parcelable.ClassLoaderCreator<T> {
            override fun createFromParcel(source: Parcel, loader: ClassLoader) = create(source, loader)

            override fun createFromParcel(source: Parcel) = createFromParcel(source, T::class.java.classLoader)

            override fun newArray(size: Int) = arrayOfNulls<T>(size)
        }
```

Our final class has now been reduced to just 15 lines of code and is way more readable:

```Kotlin
class Person(val name: String, val age: Int) : KParcelable {

    private constructor(p: Parcel) : this(
            name = p.readString(),
            age = p.readInt())

    override fun writeToParcel(dest: Parcel, flags: Int) {
        dest.writeString(name)
        dest.writeInt(age)
    }

    companion object {
        @JvmField val CREATOR = parcelableCreator(::Person)
    }
}
```
### 3. Extending Parcel

Parcel only supports a handful of types to serialize. What if we could extend it to support more types, so that writing an Enum to a Parcel would be as simple and as efficient as writing an Int ? That’s exactly what Kotlin [extension functions](https://kotlinlang.org/docs/reference/extensions.html#extension-functions) are made for.

```Kotlin
inline fun <reified T : Enum<T>> Parcel.readEnum() =
        readInt().let { if (it >= 0) enumValues<T>()[it] else null }

inline fun <T : Enum<T>> Parcel.writeEnum(value: T?) =
        writeInt(value?.ordinal ?: -1)
```
We can now write an Enum to a Parcel using this syntax:

```Kotlin
dest.writeEnum(gender)
```
Làm thế nào để các extension functions sử dụng nullable types, so they can be used with both **nullable** and **non-null** class members. Các thỏa hiệp duy nhất của giải pháp này là nó buộc bạn phải sử dụng `**!!**` khi đọc lại một giá trị **không phải null** cho một **non-null member**:

```Kotlin
gender = p.readEnum<Gender>()!!
```
Điều này là an toàn vì bạn biết rằng giá trị được ghi vào **Parcel** không phải là null ở nơi đầu tiên. Nếu bằng cách nào đó bạn nhận được một giá trị null ở đây, nó có nghĩa là bạn đã thực hiện một sai lầm rất lớn trong serializing code của bạn và **NullPointerException** là xứng đáng.

Một phương pháp Parcel hữu ích khác mà tôi đã đề cập ở trên là `**Parcel.readTypedObject ()**` và `Parcel.writeTypedObject ()` nên được sử dụng để reading or writing thành members when biết cụ thể type. These methods are only available since API 23 and not yet part of the support library, but their implementation is đơn giản. We can create compatibility versions working on any Android release using simple Kotlin extension functions:

```Kotlin
fun <T : Parcelable> Parcel.readTypedObjectCompat(c: Parcelable.Creator<T>) =
        readNullable { c.createFromParcel(this) }

fun <T : Parcelable> Parcel.writeTypedObjectCompat(value: T?, flags: Int) =
        writeNullable(value) { it.writeToParcel(this, flags) }
```
Lưu ý rằng tôi trích ra các phần xử lý null của mã cho các hàm nội tuyến bên ngoài `readNullable ()` và `writeNullable () `để chúng có thể được tái sử dụng bởi các chức năng khác.

```Kotlin
inline fun <T> Parcel.readNullable(reader: () -> T) =
        if (readInt() != 0) reader() else null

inline fun <T> Parcel.writeNullable(value: T?, writer: (T) -> Unit) {
    if (value != null) {
        writeInt(1)
        writer(value)
    } else {
        writeInt(0)
    }
}
```
As a last example, these function calls can be grouped with `apply()`, `run()` or `with()` to giảm cách thức rườm rà thành đơn giản tối thiểu nhất:

```Kotlin
override fun writeToParcel(dest: Parcel, flags: Int) = with(dest) {
    writeString(name)
    writeInt(age)
    writeEnum(gender)
    writeDate(birthDate)
    writeTypedObjectCompat(address, flags)
}
```

### Full source code of the Parcelable utilities

```Kotlin
package be.digitalia.sample

import android.os.Parcel
import android.os.Parcelable
import java.math.BigDecimal
import java.math.BigInteger
import java.util.*


interface KParcelable : Parcelable {
    override fun describeContents() = 0
    override fun writeToParcel(dest: Parcel, flags: Int)
}

// Creator factory functions

inline fun <reified T> parcelableCreator(
        crossinline create: (Parcel) -> T) =
        object : Parcelable.Creator<T> {
            override fun createFromParcel(source: Parcel) = create(source)
            override fun newArray(size: Int) = arrayOfNulls<T>(size)
        }

inline fun <reified T> parcelableClassLoaderCreator(
        crossinline create: (Parcel, ClassLoader) -> T) =
        object : Parcelable.ClassLoaderCreator<T> {
            override fun createFromParcel(source: Parcel, loader: ClassLoader) =
                    create(source, loader)

            override fun createFromParcel(source: Parcel) =
                    createFromParcel(source, T::class.java.classLoader)

            override fun newArray(size: Int) = arrayOfNulls<T>(size)
        }

// Parcel extensions

inline fun Parcel.readBoolean() = readInt() != 0

inline fun Parcel.writeBoolean(value: Boolean) = writeInt(if (value) 1 else 0)

inline fun <reified T : Enum<T>> Parcel.readEnum() =
        readInt().let { if (it >= 0) enumValues<T>()[it] else null }

inline fun <T : Enum<T>> Parcel.writeEnum(value: T?) =
        writeInt(value?.ordinal ?: -1)

inline fun <T> Parcel.readNullable(reader: () -> T) =
        if (readInt() != 0) reader() else null

inline fun <T> Parcel.writeNullable(value: T?, writer: (T) -> Unit) {
    if (value != null) {
        writeInt(1)
        writer(value)
    } else {
        writeInt(0)
    }
}

fun Parcel.readDate() =
        readNullable { Date(readLong()) }

fun Parcel.writeDate(value: Date?) =
        writeNullable(value) { writeLong(it.time) }

fun Parcel.readBigInteger() =
        readNullable { BigInteger(createByteArray()) }

fun Parcel.writeBigInteger(value: BigInteger?) =
        writeNullable(value) { writeByteArray(it.toByteArray()) }

fun Parcel.readBigDecimal() =
        readNullable { BigDecimal(BigInteger(createByteArray()), readInt()) }

fun Parcel.writeBigDecimal(value: BigDecimal?) = writeNullable(value) {
    writeByteArray(it.unscaledValue().toByteArray())
    writeInt(it.scale())
}

fun <T : Parcelable> Parcel.readTypedObjectCompat(c: Parcelable.Creator<T>) =
        readNullable { c.createFromParcel(this) }

fun <T : Parcelable> Parcel.writeTypedObjectCompat(value: T?, parcelableFlags: Int) =
        writeNullable(value) { it.writeToParcel(this, parcelableFlags) }
```

Thank full and cover by [article](https://medium.com/@BladeCoder/reducing-parcelable-boilerplate-code-using-kotlin-741c3124a49a)

