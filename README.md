# shrink-backup

`shrink-backup` là script Bash để tạo hoặc cập nhật ảnh đĩa `.img` có thể khởi động từ hệ thống Linux SBC. Script sao chép các tệp bằng `rsync`, và có thể tự tính kích thước ảnh cũng như cấu hình tự mở rộng filesystem khi khởi động (tùy hệ điều hành và filesystem).

Bản repo này dùng `exclude.txt` cùng tùy chọn `-t` để loại trừ các đường dẫn khi sao lưu.

## Hệ điều hành và filesystem tương thích

Script được thiết kế cho Linux SBC; việc nhận diện bản phân phối chủ yếu để cấu hình chức năng tự mở rộng filesystem sau khi khởi động. Theo danh sách tương thích và phần nhận diện trong mã nguồn, các hệ điều hành có hỗ trợ tự mở rộng gồm:

- Raspberry Pi OS (Trixie và các phiên bản cũ hơn)
- Armbian
- Manjaro ARM
- DietPi
- Arch Linux ARM
- Kali ARM
- Ubuntu Server ARM (Ubuntu vốn có thể tự mở rộng; tùy chọn `-e` tắt chức năng này trong ảnh)

Trong script, Armbian được nhận diện qua `/etc/armbian-release` hoặc thông tin `armbian` trong `/etc/os-release`, sau đó liên kết dịch vụ `armbian-resize-filesystem.service` để tự mở rộng.

Filesystem root được hỗ trợ là `ext4`, `f2fs` và `btrfs` có subvolume. Lưu ý: `f2fs` không hỗ trợ tự mở rộng lúc khởi động và không hỗ trợ thao tác resize khi cập nhật ảnh. Các hệ điều hành khác có thể vẫn chạy được chức năng tạo/cập nhật backup nếu đáp ứng yêu cầu Linux, filesystem và tiện ích phụ thuộc, nhưng script có thể báo hệ điều hành không xác định và không cấu hình tự mở rộng. Danh sách trên là các hệ điều hành được upstream nêu là đã kiểm thử/hỗ trợ autoexpansion; không nên hiểu là mọi phiên bản hay mọi phần cứng đều đã được kiểm thử.

## Yêu cầu

- Linux và Bash.
- Chạy bằng `root` (ví dụ qua `sudo`).
- Các tiện ích hệ thống mà script sử dụng phải được cài đặt. README upstream liệt kê `fdisk`, `sfdisk`, `dd`, `parted`, `e2fsck`, `truncate`, `rsync` và công cụ `mkfs` tương ứng với filesystem; `sgdisk` cần khi bảng phân vùng GPT.

## Cài đặt/chạy

Giữ `shrink-backup` và `exclude.txt` cùng một thư mục. Đảm bảo script có quyền thực thi:

```bash
chmod +x shrink-backup
```

Khi dùng `-t`, `exclude.txt` phải tồn tại trong cùng thư mục với script. Chạy script với `-t` trong mọi lệnh sao lưu muốn áp dụng danh sách loại trừ:

```bash
sudo ./shrink-backup -t -a /path/to/backup.img
```

Lệnh trên tạo ảnh mới và để script tự tính kích thước root partition. Đường dẫn thư mục chứa ảnh sẽ tự động bị loại khỏi bản sao lưu.

### Các ví dụ thường dùng

Tạo ảnh với kích thước tính tự động, dùng `exclude.txt`:

```bash
sudo ./shrink-backup -t -a /path/to/backup.img
```

Tạo ảnh, thêm 1024 MiB dung lượng phụ:

```bash
sudo ./shrink-backup -t /path/to/backup.img 1024
```

Cập nhật ảnh đã có, dùng danh sách loại trừ và tự điều chỉnh kích thước khi cần:

```bash
sudo ./shrink-backup -U -t -a /path/to/backup.img
```

Cập nhật ảnh và thêm 1024 MiB cho root partition:

```bash
sudo ./shrink-backup -U -t /path/to/backup.img 1024
```

Xem trợ giúp hoặc phiên bản:

```bash
./shrink-backup --help
./shrink-backup --version
```

Các tùy chọn có thể kết hợp; ví dụ `-Uta` tương đương `-U -t -a`.

## Cấu hình `exclude.txt`

Mỗi dòng là một đường dẫn tuyệt đối hoặc mẫu `rsync` để loại trừ. Ví dụ:

- `/directory` loại trừ toàn bộ thư mục.
- `/directory/*` giữ thư mục nhưng loại trừ nội dung bên trong.
- `/directory*` khớp các tên bắt đầu bằng `/directory`.

Không dùng `~` thay cho đường dẫn tuyệt đối. Danh sách trong file này được dùng khi có `-t`; kiểm tra kỹ các mount ngoài và phân vùng phụ. `rsync` có thể đi qua ranh giới filesystem, và dữ liệu không bị loại trừ có thể được đưa vào root partition của ảnh thay vì tạo thành phân vùng riêng.

## Lưu ý an toàn

- Script cần quyền root và thao tác với thiết bị/phân vùng, loop device, mount và ảnh đĩa. Xác nhận đúng đường dẫn file ảnh và đọc thông tin xác nhận trên màn hình trước khi tiếp tục.
- Không thêm `-y` nếu chưa hiểu rõ các cảnh báo; tùy chọn này bỏ qua lời nhắc xác nhận.
- Hãy kiểm tra ảnh bằng cách khôi phục/thử khởi động trên thiết bị phù hợp. Ghi ảnh `.img` lên thiết bị lưu trữ sẽ ghi đè dữ liệu trên thiết bị đích.
- Nếu root là `btrfs`, wiki upstream mô tả cơ chế subvolume riêng; `exclude.txt` không thay thế cấu hình loại trừ subvolume chuyên biệt.

## Tham khảo

- [Wiki: Using shrink-backup](https://github.com/UnconnectedBedna/shrink-backup/wiki/Using-shrink%E2%80%90backup)
- [Mã nguồn upstream](https://github.com/UnconnectedBedna/shrink-backup)
- [License](LICENSE)
