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

The newest and lóng lánh of Google’s libraries. Một trong những trọng tâm của official architecture guidelines, Room provides 1 lớp trừu tượng qua SQLite để cho phép truy cập cơ sở dữ liệu trôi chảy while tận dụng được power of SQLite. Nó là một cách rất tốt cho việc giấu đi the SQL và trưng bày ra một cách clean, có thể hiểu được các Java methods to the developer. So, remember khi tôi nói không cần truy vấn? Well, now we’re going to write some queries! But don’t worry, Room có 1 số tính năng an toàn cảnh báo cho bạn trong một số trường hợp khó chịu.

Kể từ khi, tại thời điểm writing this article (and có lẽ lâu sau này), Room is the popular kid in town, I’ll keep its introduction as short as I can.

Có 3 components chính in Room, tất cả đều thể hiện dưới dạng annotations:

**Database**: You can use this component to create a database holder(_giống như người giữ data_). The annotation định nghĩa các danh sách thực thể, and nội dung class’s - danh sách các đối tượng truy cập dữ liệu (DAOs). Nó cũng là điểm cho các kết nối cơ bản.

The annotated class should be an abstract class that extends RoomDatabase. You can một cách thể hiện của nó bằng cách calling `Room.databaseBuilder()` or `Room.inMemoryDatabaseBuilder()`.

**Entity**: This component đại diện cho a class that holds 1 hàng database. For each entity, 1 bản cơ sở dữ liệu được tạo ra để chứa items. You must tham khảo thêm the entity class through the entities array in the Database class.

**DAO**: This component đại diện cho a class or interface như là a **Data Access Object**(đối tượng truy cập dữ liệu). DAOs xác định các method truy cập cơ sỡ dữ liệu. Class sử dụng **annotation** với `@Database` chứa một phương pháp trừu tượng có 0 đối số(arguments) và trả về class annotation with `@Dao`. 

The following are 3 implementations of the above-mentioned components:

```Kotlin
@Entity(tableName = “task”)
data class Task(@ColumnInfo(name = “completed_flag”) var completed: Boolean = false,
 @ColumnInfo(name = “task_desciption”) var description: String) {
 @ColumnInfo(name = “id”)
 @PrimaryKey(autoGenerate = true) var id: Long = 0
}
@Dao interface TaskDao {
 @Query(“select * from task”)
 fun getAllTasks(): List<Task>
@Query(“select * from task where id = :p0”)
 fun findTaskById(id: Long): Task
@Insert(onConflict = REPLACE)
 fun insertTask(task: Task)
@Delete
 fun deleteTask(task: Task)
}
@Database(entities = arrayOf(Task::class), version = 1, exportSchema = false)
abstract class AppDatabase : RoomDatabase() {
abstract fun taskDao(): TaskDao
}
```
Creating a database and calling its methods is as simple as this:
```Kotlin
var database = Room.databaseBuilder(context, AppDatabase::class.java,”db”).allowMainThreadQueries().build()
database.taskDao().insertTask( Task(description = “simple!”) )
```
### [ObjectBox](http://objectbox.io/)
Là người mới nhất trong nhóm, ObjectBox brings a lot to the table. 
Here are some of the top highlights of the newcomers:

**Speed**: Just like **Realm**, **ObjectBox** offers excellent performance, sometimes vượt mặt về sau (more on that later).

**QueryBuilder**: With **ObjectBox** you simply query for objects at compile time.

**Object Relations**: Object references / relationships are a built-in type; they are native references.

**No manual schema migrations**: Nó chăm sóc các phiên bản đối tượng mới với thuộc tính được thêm, xóa và đổi tên.

_[more](http://objectbox.io/features/)_

So how does it look like in practice?

The must-have model should look quen thuộc by now:
```Kotlin
@Entity
data class Note (
 @Id var id: Long = 0,
 val text: String
)
```

**ObjectBox** làm việc với các Object được gọi là **Boxes** để lưu trữ và làm việc với data. Chỉ có 2 dòng phân chia bạn làm việc với database:

The “**Box Store**” object should nằm trong in your Application class:
```Kotlin
MyObjectBox.builder().androidContext(App.this).build()
```
Và cá nhân "Boxes" cho mỗi mô hình mà bạn có trong database của bạn. Các **boxes** này sẽ phục vụ như là một điểm tương tác giữa bạn và database.

```Kotlin
var notesBox = boxStore.boxFor(Note::class.java)
```
Một chi tiết quan trọng là các loại **boxes** này được automatically generated, có nghĩa là không cần phải lo lắng!

Bạn đã sẵn sàng để đi, và đây là một số trong những phương pháp có sẵn để bạn sử dụng:
```Kotlin
notesBox.put(note)
notesBox.remove(note)
notesBox.count()
```
## The Comparison

Cho đến nay, all libraries đều làm một điều là có thể sử dụng hoặc không sử dụng the use of SQL. Tuy nhiên, đó là sự khác biệt của họ mà chúng tôi quan tâm. Trong các hình ảnh tiếp theo, tôi đã thử nghiệm hiệu suất của mỗi trong ba cách tiếp cận, using this open-source benchmarking [app](https://github.com/objectbox/objectbox-performance).

![Performance for 100k/10k elements measured in ms]

