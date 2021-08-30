# Nội dung
Bài này sẽ giới thiệu bao gồm các nội dung sau:

- Giải thích về JVM, JRE và JDK
- Cài đặt môi trường Java
- Cấu hình Java

# Giải thích về JVM, JRE và JDK
**JVM (Java Virtual Machine)** là môi trường dùng để chạy ứng dụng được viết bằng ngôn ngữ lập trình Java. JVM giúp Java có thể chạy nhiều nền tảng (Platform) khác nhau, mỗi nền tảng sẽ có Platform tương ứng như JVM giành cho Linux, Mac, Window… nhưng cơ chế hoạt động đều như nhau nên khi ta viết ứng dụng Java trên Window vẫn có thể chạy được trên Linux, Mac và ngược lại.

**JRE (Java Runtime Enviroment)** bao gồm các thư viện, JVM và những thành phần bổ sung để chạy những ứng dụng được viết bằng Java. Những máy tính của người dùng bình thường chỉ cần cài đặt JRE là đủ chạy ứng dụng Java Desktop (được viết từ những thư viện AWT, Swing hay JavaFX)

**JDK (Java Development Kit)** giành cho các lập trình viên Java là tập hợp JRE và những công cụ cần thiết để phát triển ứng dụng bằng Java. Ví dụ như trình biên dịch javac dùng để biên dịch java thành file **bytecode .class.**

# Cài đặt môi trường Java
Bây giờ ta sẽ tải JDK để cài đặt môi trường Java. Ta sẽ tải tại trang oracle ở trang bên dưới: https://www.oracle.com/java/technologies/javase-downloads.html

# Cấu hình Java
- Sau khi cài đặt Java thành công ta hãy vào mục lưu jdk, như chúng ta đã viết thì mục jdk của máy Kteam được lưu ở C:\Program Files\Java\jdk_phiên bản\ (Ví dụ: C:\Program Files\Java\jdk-16.0.1\bin). Sau khi vào, ta hãy mở folder bin
![Java Bin](https://i.imgur.com/epx3agx.png)
- Đầu tiên nhấn chuột phải vào This PC chọn Properties
- Vào Advanced System Settings

![Advanced System Settings](https://i.imgur.com/NqKPg5j.png)

- chọn Environment Variable

![Environment Variable](https://i.imgur.com/6DeatKv.png)

-> Ở phần System variables ta chọn mục Path -> chọn edit

![How to edit](https://i.imgur.com/13xR60T.png)

- click nút New -> copy đường dẫn folder bin của jdk java

![Edit path](https://i.imgur.com/C1QMKoG.png)

# Kết luận
- Như vậy chúng ta đã tìm hiểu cách cài đặt và cấu hình môi trường Java
- Bài sau sẽ giới thiệu đến bạn về **Viết chương trình Java đầu tiên**