### Scoping functions 
I will focus on is `run, with, T.run, T.let, T.also and T.apply`. I call them is **scoping functions** 

1 cách đơn giản nhất minh hoạ cho `run` function

```Kotlin
fun test() {
  var mood = "I am sad"
  
  run {
      val mood = "I am happy"
      println(mood) // I am happy
  }
  println(mood) // I am sad
}
```
Như bạn thấy phía trên, bên trong `test()` function, bạn có phạm vi riêng biệt nơi mà bạn có thể định nghĩa lại `mood` thành `I am happy` trước khi `println()`.

Hàm này dường như không hữu ích cho lắm. 
