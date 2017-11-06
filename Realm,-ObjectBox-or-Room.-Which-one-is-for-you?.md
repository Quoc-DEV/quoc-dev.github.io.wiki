Choices, choices, choices. Khi nói đến lưu data, Android developers có rất nhiều lựa chọn vì những thư viện có sẵn. I will be so sánh the big-league players:
* The newly announced **Room Persistence Library**
* The age-old **Realm**
* The lesser known **ObjectBox**, which recently came out of beta.
The final choice, I để dành to you, however by the end it should be (more or less) clear which one comes on top. However, before we get to the clash of the titans, let’s introduce them first.

### [REALM](https://realm.io/)
Kể từ khi có khái niệm (around 2011, originally as “TightDB”) Realm đã được rất nhiều developers choice. Why, you ask? Simplicity (uses almost standard Java objects), speed (written mostly in C++) and SQL (none of it). Không đi vào quá sâu hay chi tiết, khởi tạo a Realm database is simple, using it — even more so. The library needs tối thiểu setup and the [official documentation](https://realm.io/docs/java/latest/) does a good job for help you xử lý trơn tru.

A model for the object cho lưu trữ là điều đầu tiên chúng ta cần:
```Kotlin
open class Box (
@PrimaryKey var size: Long = 0, 
var name: String = "", 
@Ignore var tempReference: Int = 0) : RealmObject() {}
```
> The only thing đáng lưu ý ở đây là if you use **Kotlin**, all of your variables must have default values, so let’s move on.

Using Realm is as simple as this:Using Realm is as simple as this:
```Kotlin
Realm.init(context)
val realm = Realm.getDefaultInstance()
val box = realm.where(Box::class.java).findFirst()
realm.executeTransaction {
//modifying an exsiting object
 box.size = 20
 box.name = "John"
//creating a new object
 val secondBox = realm.createObject(Box::class.java)
 secondBox.size = 30
}
```
[Full example](https://github.com/realm/realm-java/tree/master/examples/kotlinExample)

### [Room Persistence Library](https://developer.android.com/topic/libraries/architecture/room.html)




