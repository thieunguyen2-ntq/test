<!--
**Leave blank if not available**
 -->

## Issue (backlog link)
- Link:[ REPG-XXXX](https://cnctor.backlog.jp/view/REPG-XXXX)

## Releated PRs:
- Link

## Release Step
- migration path
- schedule cmd
- ...

## Review Checklist
- [x] Viết tài liệu
- [x] Tạo API
- [x] Hoàn thành login
- [ ] Độ dài method không quá 40 Line of CodeHãy tiến tới việc mỗi hàm xử lý 1 công việc.Tách hàm ngay cả khi nó chỉ được call 1 lần bởi 1 hàm khác. Tuy là tính re-use thấp nhưng tính bảo trì lại cao.(Giúp cho người sau có thể dễ dàng hiểu được code)
- [ ] Tên hàm đã phản ánh đúng nội dung xử lý của source code chưa?(Nói cách khác, nếu người ngoài đọc tên hàm thì họ có thể hình dung được toàn bộ nội dung xử lý không)Ví dụ tên hàm là getUserList() nhưng bên trong lại bao gồm cả xử lý export User ra csv thì tên hàm đang không phản ánh ĐỦ nội dung xử lý.
- [ ] Tên hằng số phải viết HOA
- [ ] Những cái đang là Hard-Code thì phải đưa thành Hằng số
- [ ] Trước và sau Block của if - else, foreach, while phải có dòng trống <blank>Sau bock bất kì nên có 1 dòng blank/ trước block thì có thể optional(Trừ trường hợp mà khai báo biến sử dụng bên trong block)
- [ ] Trong 1 hàm, số level của if-else, foreach không quá 3
- [ ] Không thao tác SELECT, INSERT, UPDATE, DELETE với DB trong vòng lặp (while, foreach...)
- [ ] Return ngay nếu có thể để giảm level của if-elseVí dụBad code:if ($isEmpty) {  // TODO} else {  if ($isLoggedIn) {  } else {  }}Good code:if ($isEmpty) {  // TODO  return;}if ($isLoggedIn) {} else {}
- [ ] Format code theo 1 số rule・Giữa các biến, các toán tử cần có 1 dấu cách để dễ đọc・Indent sử dụng space thay vì tab　・PHP/HTML/CSS sử dụng 4 space (không áp dụng với Smarty)　・Shell script sử dụng 2 space・Chỉ format phần code của mình thay đổi
- [ ] Không để lại hàm console.log() khi code JavaScript
- [ ] Có bổ sung thêm biến .env không? Nếu bổ sung đã thêm vào file .env.example chưa?
- [ ] Single responsibility principleMột class hay method chỉ làm một nhiệm vụ duy nhất
- [ ] Fat Services/Models, skinny controllersĐảm bảo code ở controller là tối giản nhất,Logic sẽ được chuyển xử lý ở tầng Service
- [ ] Đã có xử lý ghi log trong trường hợp phát sinh Exception
- [ ] ① Có thực hiện ALTER bảng nào trong DB không?
② Đã xem xét tới số lượng bản ghi của bảng khi ALTER chưa?
③ ALTER bảng trong thời gian làm việc của store hay thực hiện vào ban đêm?
④ Đã setting default value khi ALTER chưa?
① Có câu SQL lấy số lượng bản ghi lên tới vài chục nghìn hoặc hàng triệu bản ghi không?② Với câu SQL ở ① thì có xử lý chunk chưa?
- [ ] Dữ liệu đầu vào đã validate kiểu dữ liệu, MIN length, MAX length, MIN và MAX value chưa?(có trường hợp không validate thì dẫn tới tính toán tiền bị sai hoặc lỗi server)
- [ ] Đã check lại code khi include class hoặc file mới chưa?
- [ ] ① Có thêm thư viện JS mới không?
- [ ] ① Thư viện mới có xung đột với thư viện hiện tại không?
- [ ] Copy code của người khác hoặc dùng code cũ đã・Kiểm tra peformance chưa?・Kiểm tra tính đúng đắn chưa?
