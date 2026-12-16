# Bandit: Level 0 → 11

## Level 0 → 1
- Mục tiêu: Kết nối vào máy Bandit bằng SSH, tìm mật khẩu cho level sau trong file ở thư mục home
- Lệnh đã dùng: `ssh`, `ls`, `cat`
- Cách làm: Dùng `ssh` đăng nhập vào máy, `ls` xem file có trong thư mục, rồi `cat` để đọc file
- Học được: Cách kết nối vào máy từ xa bằng `ssh` và đọc file trong thư mục home

## Level 1 → 2
- Mục tiêu: Đọc mật khẩu trong file có tên là `-`
- Lệnh đã dùng: `ls`, `cat`
- Cách làm: Dùng `ls` xem file, vì tên file chỉ là `-` nên dùng `cat ./-` để chỉ rõ đường dẫn tới file
- Học được: Tên file bắt đầu bằng `-` dễ bị shell hiểu nhầm là tùy chọn của lệnh (hoặc đầu vào chuẩn), nên phải thêm `./` phía trước để chỉ rõ đó là đường dẫn tới file

## Level 2 → 3
- Mục tiêu: Đọc mật khẩu trong file có tên chứa dấu cách
- Lệnh đã dùng: `ls`, `cat`
- Cách làm: Đặt cả tên file trong dấu `""` khi dùng `cat`
- Học được: Dấu cách làm shell tách tên thành nhiều phần, nên phải bọc trong `""` hoặc thêm `\` trước dấu cách

## Level 3 → 4
- Mục tiêu: Tìm mật khẩu trong file ẩn nằm trong thư mục `inhere`
- Lệnh đã dùng: `ls -a`, `cd`, `cat`
- Cách làm: `cd inhere`, rồi `ls -a` mới thấy file ẩn `...Hiding-From-You`, sau đó `cat` để đọc
- Học được: File có tên bắt đầu bằng dấu `.` là file ẩn, `ls` thường không hiện, phải thêm `-a`

## Level 4 → 5
- Mục tiêu: Tìm mật khẩu trong file duy nhất đọc được (human-readable) trong thư mục `inhere`
- Lệnh đã dùng: `ls`, `cd`, `file`, `cat`
- Cách làm: Vào thư mục `inhere`, dùng `file ./*` để xem loại của từng file, rồi `cat` file có loại là văn bản (ASCII text)
- Học được: Dùng `file` để biết một file là văn bản hay dữ liệu nhị phân mà không cần mở nó ra

## Level 5 → 6
- Mục tiêu: Tìm mật khẩu trong file ở thư mục `inhere` thỏa 3 điều kiện: đọc được, dung lượng 1033 byte, không thực thi được
- Lệnh đã dùng: `find`, `cat`
- Cách làm: Dùng `find . -type f -size 1033c ! -executable` để lọc ra đúng file, rồi `cat` để đọc
- Học được: `find` có thể lọc file theo loại (`-type`), kích thước (`-size`) và quyền thực thi (`-executable`)

## Level 6 → 7
- Mục tiêu: Tìm mật khẩu ở đâu đó trên máy chủ, file thỏa các điều kiện về chủ sở hữu, nhóm và kích thước
- Lệnh đã dùng: `find`, `cat`
- Cách làm: Dùng `find /` tìm toàn máy theo điều kiện người dùng (`-user`), nhóm (`-group`) và kích thước (`-size`), thêm `2>/dev/null` để ẩn các thông báo lỗi do không đủ quyền, rồi `cat` file tìm được
- Học được: `find` có thể quét toàn bộ hệ thống theo nhiều điều kiện, và `2>/dev/null` giúp bỏ các dòng báo lỗi cho dễ đọc kết quả

## Level 7 → 8
- Mục tiêu: Tìm mật khẩu trong file `data.txt`, nằm ngay cạnh từ `millionth`
- Lệnh đã dùng: `grep`
- Cách làm: Dùng `grep millionth data.txt` để in ra dòng chứa từ đó, mật khẩu nằm cạnh
- Học được: `grep` lọc ra dòng chứa từ khóa trong file rất lớn, nhanh hơn nhiều so với đọc bằng mắt

## Level 8 → 9
- Mục tiêu: Tìm mật khẩu trong `data.txt`, là dòng duy nhất chỉ xuất hiện 1 lần
- Lệnh đã dùng: `sort`, `uniq`
- Cách làm: `sort data.txt | uniq -u`, `sort` xếp các dòng giống nhau nằm cạnh nhau, dấu `|` chuyển kết quả sang `uniq -u` để chỉ in dòng xuất hiện đúng 1 lần
- Học được: `uniq` chỉ so sánh các dòng liền kề nên phải `sort` trước, và dấu `|` nối nhiều lệnh thành một dòng

## Level 9 → 10
- Mục tiêu: Tìm mật khẩu trong file nhị phân, nằm giữa vài chuỗi đọc được và có nhiều dấu `=` ở phía trước
- Lệnh đã dùng: `strings`, `grep`
- Cách làm: `strings data.txt | grep "=="` để lấy các chuỗi chữ trong file nhị phân rồi lọc những dòng có dấu `=`
- Học được: `strings` trích các chuỗi đọc được ra khỏi file nhị phân

## Level 10 → 11
- Mục tiêu: Đọc mật khẩu trong file đã được mã hóa dạng base64
- Lệnh đã dùng: `base64 -d`
- Cách làm: `base64 -d data.txt` để giải mã nội dung
- Học được: Base64 chỉ là cách mã hóa dạng (encode) để truyền dữ liệu, không phải mã hóa bảo mật, ai cũng giải ngược được mà không cần khóa
