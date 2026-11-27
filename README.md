# Website chúc mừng sinh nhật – Matrix Rain

## Chạy thử
1. Giải nén thư mục.
2. Mở thư mục bằng VS Code.
3. Cài extension **Live Server**.
4. Nhấn chuột phải `index.html` → **Open with Live Server**.

## Chỉnh nội dung
Mở `index.html`, tìm phần `CẤU HÌNH` ở đầu thẻ `<script>`.

- `name`: tên người nhận
- `birthDate`: ngày sinh
- `birthdayDate`: ngày tổ chức
- `age`: tuổi hiển thị
- `openingMessage`: thông điệp cảnh 3
- `finalGreeting`: lời chúc bên trong trái tim
- `finalSubtitle`: dòng phụ cuối

Ba trường thông điệp/lời chúc đang để trống. Muốn xuống dòng, dùng `\n`.

## Thêm nhạc
Chép MP3 vào `assets/audio/`, sau đó sửa:
`audioFile: "./assets/audio/ten-nhac.mp3"`

Người xem nhấn nút **BẬT NHẠC** để phát vì trình duyệt thường chặn tự động phát âm thanh.

## Đưa lên Vercel
1. Tải toàn bộ thư mục lên GitHub.
2. Vào Vercel → Add New → Project.
3. Chọn repository.
4. Framework chọn **Other**.
5. Không cần Build Command; deploy thư mục gốc.
6. Dùng đường link Vercel để tạo mã QR.

## Lưu ý
- Ưu tiên điện thoại nằm ngang; máy tính tự bỏ qua màn hình xoay.
- Website chỉ yêu cầu xoay ngang trên thiết bị di động; máy tính bỏ qua cảnh này. Trang phát hiện hướng màn hình, không ép khóa xoay vì nhiều trình duyệt không cho phép.
- Matrix Rain chỉ lấy ký tự từ `HAPPY BIRTHDAY`.
- Toàn bộ nội dung hiển thị là tiếng Việt, ngoại trừ `HAPPY BIRTHDAY`.


## Cập nhật Matrix Rain V1.1
- Mật độ cột dày hơn (khoảng cách cột nhỏ hơn).
- Mỗi cột là chuỗi ký tự theo thứ tự từ HAPPYBIRTHDAY.
- Ký tự đứng yên theo từng vị trí trong dòng rơi, không bốc chữ ngẫu nhiên mỗi frame.
- Chữ sáng và rõ hơn, tốc độ rơi chậm hơn để dễ quan sát.
