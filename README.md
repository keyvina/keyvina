# KeyVina

Bộ gõ tiếng Việt cho máy Mac, chạy từ macOS 14. Repo này là nơi tải app.

> Bản đầu tiên (0.1.0) chưa đăng. Khi nào mục Releases có bản thì lệnh cài bên dưới mới chạy được.

```
gõ    mai minhf review code rooif deploy nhes
ra    mai mình review code rồi deploy nhé
```

- Gõ lẫn tiếng Anh không phải đổi bàn phím. KeyVina nhìn cả câu rồi mới chọn, nên `max` đứng sau "chạy" thì ra "max", đứng sau "quét" thì ra "mã". Chọn sai thì nhấn ⌃⌥ để đổi lại từ vừa gõ.
- Chữ đang gõ không bị gạch chân.
- Không phải cấp quyền gì. Bộ gõ không nối mạng, không ghi lại chữ đang gõ. Phần tự học chỉ nhớ những từ người dùng tự sửa và từ đứng ngay trước đó, để trên máy, xem và xoá được.
- Có Telex, VNI và gõ tắt, nhập được bảng gõ tắt của UniKey, OpenKey, EVKey. App nào để tiếng Việt, app nào để tiếng Anh thì KeyVina tự nhớ.

## Cài

Mở Terminal, dán lệnh này rồi nhấn Enter:

```bash
curl -fsSL https://github.com/keyvina/keyvina/releases/latest/download/cai-dat.sh | zsh
```

Lệnh tự chọn bản cho máy Apple Silicon hay Intel, chép bộ gõ vào `~/Library/Input Methods` và app KeyVina vào `~/Applications`, không cần mật khẩu. Cửa sổ KeyVina mở lên thì bấm "Thêm vào bàn phím" rồi làm theo là gõ được.

KeyVina chưa có chữ ký Developer ID của Apple. Tải file zip bằng trình duyệt thì macOS chặn không cho mở, nên phải cài bằng lệnh trên. Muốn biết lệnh làm gì thì tải [cai-dat.sh](https://github.com/keyvina/keyvina/releases/latest/download/cai-dat.sh) về đọc trước, nó ngắn thôi.

## Cập nhật

Mỗi ngày KeyVina xem một lần, có bản mới thì tải về, kiểm chữ ký rồi thay lúc máy đang nghỉ. Không thích thì tắt "Tự cập nhật" ở trang "Thông tin". Muốn lên bản mới ngay thì bấm "Kiểm tra ngay" ở trang đó, hoặc chạy lại lệnh cài.

## Gỡ

1. Mở cửa sổ KeyVina, tắt "Bỏ gạch đỏ dưới chữ viết đúng" nếu đang bật, để KeyVina gỡ hết từ đã thêm vào từ điển của máy.
2. Vào System Settings > Keyboard > Input Sources, bỏ các dòng KeyVina.
3. Chạy lệnh này:

   ```bash
   pkill -x keyvinaSettings; pkill -x keyvina; rm -rf ~/Library/Input\ Methods/keyvina.app ~/Applications/KeyVina.app
   ```

Cài đặt, bảng gõ tắt và từ đã học vẫn còn trên máy. Muốn xoá nốt:

```bash
rm -rf ~/Library/Application\ Support/keyvina; defaults delete com.keyvina.settings
```
