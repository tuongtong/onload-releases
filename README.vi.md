<p align="center"><img src="images/icon.png" width="112" alt="Icon Onload"></p>
<h1 align="center">Onload</h1>
<p align="center">Chép thẻ máy quay ra nhiều ổ, kiểm tra từng file và cho biết thẻ nào đã an toàn để format.</p>
<p align="center"><a href="https://github.com/tuongtong/onload-releases/releases/latest"><b>Tải cho Mac</b></a> · <a href="README.md">English</a></p>

![Onload đang chép hai thẻ sang hai SSD](images/copy-vi.png)

Onload là app Mac cho ê-kíp quay phim. App đọc thẻ một lần và ghi ra tất cả các ổ cùng lúc. Sau đó app đọc lại bản chép trên từng ổ và so checksum XXH64 với thẻ. Khi đủ số bản khớp, app báo thẻ an toàn để format.

Phát triển bởi Tống Tường.

## Chép thẻ

![Hai thẻ đã kiểm tra xong và an toàn để format](images/done-vi.png)

- Chép nhiều thẻ sang nhiều ổ trong một lượt.
- Ổ chậm ghi từ bộ đệm, nên thẻ và các ổ nhanh không phải chờ.
- Bạn chọn cần mấy bản đã kiểm tra thì app mới báo thẻ an toàn để format.
- Chép tiếp được sau khi bấm dừng, rút ổ hoặc tắt app. App giữ lại những file đã kiểm tra.
- Cascade chép từ ổ đầu sang ổ tiếp theo, và vẫn so checksum với thẻ.
- Trước khi chép, bạn có thể quét thẻ. App mở từng clip và báo clip hỏng, clip 0 byte và clip thiếu sidecar của Sony.
- Tên thư mục và tên file dùng được nhãn thẻ, dự án, ngày và số đếm. Bạn lưu được quy tắc thành preset.
- Thẻ CF và thẻ SD có icon riêng. Nếu app nhận sai, bấm chuột phải vào thẻ để đổi.
- App báo qua thông báo macOS hoặc Telegram khi chép xong hoặc có lỗi.

## Thư viện clip

![Thư viện clip với thumbnail, ổ, reel và timecode](images/library-vi.png)

- Mỗi clip đã chép có thumbnail, reel, timecode và tên các ổ đang giữ clip đó. Rút ổ ra thì clip vẫn còn trong danh sách.
- Gắn cờ, chấm sao, ghi scene, shot, take cho nhiều clip một lúc.
- Xuất báo cáo PDF có thumbnail cho khách, hoặc danh sách clip dạng ALE, FCPXML, CSV.

## Proxy và LUT

![Bảng xuất proxy có xem trước LUT](images/proxy-vi.png)

- Xuất proxy H.264, H.265 hoặc ProRes Proxy, cỡ 720p, 1080p hoặc bằng file gốc.
- Áp LUT 3D dạng `.cube` và xem trước một khung hình.
- Burn-in tên clip và timecode.
- Proxy giữ tên clip, timecode và số kênh tiếng để relink trong phần mềm dựng.

## Kiểm tra và niêm phong ổ

![Ổ không có file hỏng hay thiếu](images/verify-vi.png)

- Kiểm tra bản backup theo file ASC MHL hoặc MHL. App liệt kê file khớp, file hỏng, file thiếu và file không có trong MHL.
- Sửa file hỏng hoặc thiếu bằng một bản tốt ở ổ khác.
- Niêm phong ổ trước khi giao. App ghi một ASC MHL cho cả ổ để người nhận tự kiểm tra.
- Mỗi thẻ có báo cáo PDF và HTML ghi từng file kèm checksum.

## Cài đặt

Onload cần máy Mac chip Apple và macOS 14 trở lên. App không cần ffmpeg hay phần mềm nào khác.

1. Tải file `.dmg` ở [bản mới nhất](https://github.com/tuongtong/onload-releases/releases/latest).
2. Mở file và kéo Onload vào Applications.
3. Mở Onload. Apple chưa công chứng app này, nên macOS có thể chặn ở lần đầu. Nếu bị chặn, vào **Cài đặt hệ thống**, chọn **Quyền riêng tư & Bảo mật**, rồi bấm **Vẫn mở**.
4. Ở lần mở đầu tiên, app liệt kê các quyền còn thiếu. Bạn xem lại được bảng này trong Cài đặt.

Onload kiểm tra bản mới mỗi lần mở. App có tiếng Việt và tiếng Anh.

## Giới hạn

- Xuất proxy từ file MXF cần gói [Pro Video Formats](https://support.apple.com/106396) miễn phí của Apple.
- App chép và kiểm tra được file RAW của ARRI, RED và Blackmagic, nhưng không xuất được proxy từ các file đó.
- Thư viện clip đọc metadata máy quay từ file Sony. Máy hãng khác hiện ít thông tin hơn.

## Báo lỗi

Trong Onload, mở menu **Help** và chọn **Báo cáo lỗi…**. Bạn cũng có thể [tạo issue](https://github.com/tuongtong/onload-releases/issues).

Hình trong ảnh chụp là video mẫu do máy tạo.
