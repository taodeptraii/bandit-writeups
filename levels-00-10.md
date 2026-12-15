# Bandit: Level 0 → 10

## Level 0 → 1
- Mục tiêu: Log into the game using SSH.
- Lệnh đã dùng: `ssh`, `cat`.
- Cách làm: Dùng ls để xem những file/thư mục hiện đang có, sau đó dùng cat để đọc file.
- Học được: Cách kết nối vào máy bằng ssh và đọc file trong thư mục home.

## Level 1 → 2
- Mục tiêu: Tìm mật khẩu trong file tên '-'.
- Lệnh đã dùng: `ls`, `cat`.
- Cách làm: Dùng ls xem những file/thư mục đang có, vì tên file chỉ là '-' nên dùng `cat ./-` để chỉ rõ cho lệnh đường dẫn tới file.
- Học được: Tên file bắt đầu bằng - thì shell hiểu nhầm là tùy chọn của lệnh (hoặc đầu vào chuẩn), nên phải thêm ./ phía trước để chỉ rõ đó là đường dẫn tới file.

## Level 2 → 3
- Mục tiêu: Đọc file có tên chứa dấu cách
- Lệnh đã dùng: `ls`, `cat`
- Cách làm: Đặt cả tên file trong dấu `""` khi dùng `cat`
- Học được: Dấu cách làm shell tách tên thành nhiều phần, nên phải bọc trong `""` hoặc thêm `\` trước dấu cách

## Level 3 → 4
- Mục tiêu: Tìm password trong file ẩn nằm trong thư mục `inhere`
- Lệnh đã dùng: `ls -a`, `cd`, `cat`
- Cách làm: `cd inhere`, rồi `ls -a` mới thấy file ẩn `...Hiding-From-You`, sau đó `cat` để đọc
- Học được: File có tên bắt đầu bằng dấu `.` là file ẩn, `ls` thường không hiện, phải thêm `-a`

## Level 4 → 5
- Mục tiêu: Tìm mật khẩu trong thư mục human-readable trong thư mục 'inhere'.
- Lệnh đã dùng: `ls`, `cd`, `cat`, `find`.
- Cách làm: Phần đầu như level trên, sau đó dùng `file ./*` để xem loại của từng file rồi đọc file có đáp án.
- Học được: Cách xem loại của từng file.

## Level 5 → 6
- Mục tiêu: Tìm mật khẩu trong tệp ở thư mục 'inhere' và có đủ 3 điều kiện: human-readable, 1033 bytes, không thể thực thi.
- Lệnh đã dùng: `ls`, `cd`, `cat`, `find`.
- Cách làm: Tương tự như trên để xem những file có trong tệp, sau đó dùng lệnh find kèm cùng các điều kiện của file cần tìm rồi dùng cat để xem mật khẩu.
- Học được: Cách dùng tìm file dựa vào điều kiện đã biết.
