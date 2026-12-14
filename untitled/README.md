# SQL Injection

### SQLI là gì?

* SQL Injection xảy ra khi dữ liệu do người dùng kiểm soát bị đưa vào câu SQL theo cách làm thay đổi cấu trúc hoặc logic của truy vấn.
* Hậu quả: Cho phép kẻ tấn công có thể can thiệp và truy vấn ra các dữ liệu quan trọng như username,password, chiếm quyền admin, thêm sửa xóa vào cơ sở dữ liệu gây ảnh hưởng đến cả cơ sở dữ liệu.

### Các lỗ hổng SQLI cơ bản?

#### 1.  Thêm các boolen như là ![](.gitbook/assets/image.png) hoặc ![](<.gitbook/assets/image (1).png>)  vào request để lấy được toàn bộ thông tin.

* Khi xử lý yêu cầu url của client như:

{% embed url="https://insecure-website.com/products?category=Gifts" %}

* Cơ sở dữ liệu sẽ xử lý là:

<figure><img src=".gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

* Lúc này client có thể thay đổi url thành boolen để có thể truy xuất được toàn bộ dữ liệu của database products.

<figure><img src=".gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>

#### 2. Thay đổi cấu trúc và logic của truy vấn

* Vd: Khi cơ sở dữ liệu xử lý yêu cầu đăng nhập của client máy chủ xử lý &#x20;

&#x20;      <sub>_SELECT \* FROM users WHERE username = ? AND password = ?_</sub>

* Client có thể nhập ô username = administrator' —  để có thể biến đoạn sql thực thi thành

&#x20;      <sub>_SELECT \* FROM users WHERE username = 'administrator'--' AND password = 'bluecheese'_</sub>

* Từ đó có thể đăng nhập mà k cần dùng mật khẩu.

#### 3. Union attack

* UNION cho phép ghép các lệnh SELECT từ đó có thể dựa vào SELECT hợp lệ ban đầu và có thể trích xuất hoặc thử với các select tùy chỉnh do client nhập.
* Ví dụ:

&#x20;      \+ Sử dụng để check bảng có tồn tại hoặc các cột có trong bảng:&#x20;

<figure><img src=".gitbook/assets/image (6).png" alt=""><figcaption></figcaption></figure>

&#x20;      \+ Sử dụng để check kiểu dữ liệu của cột có trong bảng:

<figure><img src=".gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure>

&#x20;      \+ Sử dụng để lấy username,password của bảng:

<figure><img src=".gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>

&#x20;                           <sub>Nếu chỉ trả query về 1 cột thì sử dụng || || để nối dữ liệu như user and pass</sub>

<figure><img src=".gitbook/assets/image (10).png" alt=""><figcaption></figcaption></figure>

&#x20;      \+ Lưu ý mỗi version sql có cách truy xuất khác nhau chút, tìm hiểu trên [SQL injection cheat sheet](https://portswigger.net/web-security/sql-injection/cheat-sheet).

#### 4.Lỗ hổng SQL injection blindings bằng cách kích hoạt các phản hồi có điều kiện

* Ví dụ: Với các ứng dụng sử dụng TrackId để theo dõi truy cập, client có thể sử dụng nó như phương thức để truy xuất từ cơ sở dữ liệu.
* Sử dụng burpsuite để chặn gói tin sau đó nếu có trackid chúng ta có thể sửa gói tin sau đó truy vấn dần.
* Đầu tiên có thể thay đổi trackid thành TrackingId=?' AND '1'='1 để thử xem có thể khai thác ở đây được không. SQL sẽ thực thi kiểu\
  <sub>SELECT TrackingId FROM TrackedUsers WHERE TrackingId = '?' and '1'='1'</sub>&#x20;
* Từ đây ta có thể thực hiện truy xuất dần kiểm tra usename, độ dài password bằng các cách thức truy vấn thay đổi gói tin như:

&#x20;     \* Kiểm tra username.

&#x20;             <sub>TrackingId=xyz' AND (SELECT 'a' FROM users WHERE username='administrator')='a</sub>

&#x20;    \* Kiểm tra độ dài mật khẩu.

&#x20;             <sub>TrackingId=xyz' AND (SELECT 'a' FROM users WHERE username='administrator' AND</sub>\
&#x20;                <sub>LENGTH(password)>2)='a</sub>

&#x20;      Check mật khẩu từng kí tự bằng intruder.

<figure><img src=".gitbook/assets/image (12).png" alt=""><figcaption></figcaption></figure>

#### Cách khắc phục&#x20;

* Ứng dụng prepare statement để tách query thành 2 phần&#x20;

<figure><img src=".gitbook/assets/image (16).png" alt=""><figcaption></figcaption></figure>

* Step 1: Gửi prepared statement chưa chạy với các parameter(các giá trị không được chỉ ra <mark style="color:$danger;">**?**</mark>) chỉ tạo sẵn kế hoạch thực thi là chọn bảng nào, cột nào và cấu trúc như nào.
* Step 2: Truyền giá trị vào parameter sau đó mới thực hiện truy vấn
* **Ưu điểm** của prepare statement đó là có thể chặn được các truy vấn mà giá trị truyền vào là data/value&#x20;
* **Nhược điểm** của **prepare statement, ở Step 1** khi tạo sẵn kế hoạch sẽ làm gì với cái gì rồi thì phải cần cấu trúc từ trước tương ứng với cột, bảng, cấu sắp xếp theo cái gì. Từ đây mà những truy vấn cần input order ... cái prepare statement sẽ bó tay.
* Từ đó mà chúng ta còn filter whitelist nghĩa là ở chỗ **cần dữ liệu** luôn cho database chuẩn bị thì chúng ta sẽ có **một bảng whitelist** những dữ liệu đã được định nghĩa từ trước là an toàn.
* \#**Cốt lõi**: Không để input từ người dùng trở thành sql code ngay từ đầu, user truyền vào chỉ được hiểu là data từ đó dù người dùng nhập bất kì cái gì cũng không thể chạy cú pháp hay lệnh được

### 5.Encoding payload SQLI

Encoding trong payload để đánh lừa các biện pháp phòng thủ như WAFs bằng cách mã hóa payload bằng [obfuscate attacks](https://portswigger.net/web-security/essential-skills/obfuscating-attacks-using-encodings#obfuscation-via-xml-encoding).\
Ở đây tôi muốn đề cập đến Obfuscation via XML encoding. Là kỹ thuật mã hóa nội dung phần tử trong cấu trúcXML nhằm che giấu và tiêm các payload SQL Injection độc hại vào máy chủ để trích xuất dữ liệu.\
Ví dụ:&#x20;

<figure><img src=".gitbook/assets/image (20).png" alt=""><figcaption></figcaption></figure>

* Lab này yêu cầu phải thực hiện mã hóa nội dung xml vì nếu không cơ chế bảo mật của WAF/... sẽ phát hiện và không cho truy vấn.

&#x20;                                               ![](<.gitbook/assets/image (27).png>)\
&#x20;                                                          Response:"Attack detected"

* Convert bằng cách sử dụng extension sẵn có của burpsuite sau đó thực hiện truy vấn tên cột rồi lấy dữ liệu.\
  \+ Convert

<figure><img src=".gitbook/assets/image (24).png" alt=""><figcaption></figcaption></figure>

&#x20;    \+ Lấy tên bảng

&#x20;       SELECT column\_name\
&#x20;       FROM information\_schema.columns\
&#x20;       WHERE table\_name = 'users';\
&#x20;      convert:&#x20;

&#x20;    \+ Lấy thông tin username & password<br>
