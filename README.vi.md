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
- Cascade chạy được xen kẽ từng clip, nên ổ sau bắt đầu trước khi ổ đầu chép xong. App cũng chia thẻ luân phiên giữa các ổ được.
- Giới hạn tốc độ từng ổ, hoặc đưa một thẻ đang chờ lên đầu hàng.
- Không bao giờ ghi đè file đã có. Trùng tên mà khác nội dung thì cả thẻ vào thư mục mới, ví dụ `A001_2`.
- Xem tiến độ trên điện thoại cùng Wi-Fi. Trang này mặc định tắt, chỉ xem và không mã hóa, nên chỉ bật ở mạng tin được.
- Trước khi chép, bạn có thể quét thẻ. App mở từng clip và báo clip hỏng, clip 0 byte và clip thiếu sidecar của Sony.
- Tên thư mục và tên file dùng được nhãn thẻ, dự án, ngày và số đếm. Bạn lưu được quy tắc thành preset.
- Tự thêm ô thông tin, ví dụ địa điểm, và bắt buộc điền trước khi chép.
- Thẻ CF và thẻ SD có icon riêng. Nếu app nhận sai, bấm chuột phải vào thẻ để đổi.
- Chép từng bước: đặt sẵn thông tin ngày quay, proxy, báo cáo và tháo ổ, rồi bấm bắt đầu một lần. Tắt app giữa chừng thì lần mở sau app làm tiếp.
- App báo qua thông báo macOS hoặc Telegram khi chép xong hoặc có lỗi.

## Thư viện clip

![Thư viện clip với cây ngày quay, thumbnail và thông tin clip](images/library-vi.png)

- Clip xếp theo ngày quay, hình hoặc tiếng, và reel. Rút ổ ra thì clip vẫn còn trong danh sách.
- Tạo bin và smart folder. Gắn cờ, chấm sao, ghi scene, shot, take cho nhiều clip một lúc.
- Thêm thư mục có sẵn vào thư viện mà không cần chép lại.
- Nhập metadata từ CSV hoặc ALE. Khớp tiếng rời với hình theo timecode.
- Báo cáo PDF: tổng kết ngày quay, báo cáo clip, bảng clip, contact sheet, báo cáo ổ.
- Xuất danh sách clip dạng ALE, FCPXML, FCP7 XML, EDL và CSV.
- Tải bản gốc hoặc proxy lên Google Drive, Frame.io hoặc S3. Bạn nối tài khoản của mình, rớt mạng thì app tải tiếp.
- Dùng chung thư viện giữa nhiều máy qua một thư mục chung. App chỉ gửi thông tin clip, không gửi footage.

## Trình xem và look

![Trình xem với bảng chỉnh look và cắt khung](images/viewer-vi.png)

- Phát bằng phím J, K, L, đi từng khung hình, đặt in/out và điểm đánh dấu.
- False color, cảnh báo cháy và bệt, focus peaking, waveform.
- Mỗi clip có look riêng gồm CDL và LUT `.cube`. Có so sánh trước và sau.
- Bánh xe màu Offset, Power, Slope, kèm vectorscope, parade, waveform và histogram.
- Kho LUT có các bản chuyển log và look thông dụng. App cũng liệt kê LUT có sẵn trong DaVinci Resolve, Adobe và Final Cut Pro trên máy.
- Desqueeze, cắt khung và khung tỉ lệ. Xem 2 đến 4 clip cạnh nhau.

## Proxy

- H.264, H.265, ProRes Proxy, LT, 422, HQ, và DNxHD, DNxHR dạng MOV hoặc MXF.
- Áp look, cắt khung và chỉ xuất đoạn in/out.
- Burn-in tên clip, timecode, chữ tự đặt, QR, logo và watermark.
- Thêm tiếng rời đã khớp vào proxy.
- Proxy giữ tên clip và timecode để relink trong phần mềm dựng.

## Kiểm tra và niêm phong ổ

![Ổ không có file hỏng hay thiếu](images/verify-vi.png)

- Kiểm tra bản backup theo file ASC MHL hoặc MHL. App liệt kê file khớp, file hỏng, file thiếu và file không có trong MHL.
- Sửa file hỏng hoặc thiếu bằng một bản tốt ở ổ khác.
- Niêm phong ổ trước khi giao. App ghi một ASC MHL cho cả ổ để người nhận tự kiểm tra.
- Mỗi thẻ có báo cáo PDF và HTML ghi từng file kèm checksum.
- Xuất checksum MD5, SHA-1, SHA-256, XXH3 hoặc XXH128 cho bên nhận.

## Tự động

- Chạy script riêng hoặc gọi webhook khi bắt đầu chép, chép xong hoặc có lỗi.
- Mở Onload với thiết lập đã lưu qua liên kết `onload://`, ví dụ từ Shortcuts hoặc Stream Deck.
- Chép, kiểm tra và tạo báo cáo từ Terminal bằng `offload-cli` nằm sẵn trong app.
- Màn Nhật ký cho thấy từng ổ ghi, đọc lại hay chờ lúc nào.

## Cài đặt

Onload cần máy Mac chip Apple và macOS 14 trở lên. App không cần ffmpeg hay phần mềm nào khác.

1. Tải file `.dmg` ở [bản mới nhất](https://github.com/tuongtong/onload-releases/releases/latest).
2. Mở file và kéo Onload vào Applications.
3. Mở Onload. Apple chưa công chứng app này, nên macOS có thể chặn ở lần đầu. Nếu bị chặn, vào **Cài đặt hệ thống**, chọn **Quyền riêng tư & Bảo mật**, rồi bấm **Vẫn mở**.
4. Nhập key. App hiện mã máy, bạn gửi mã này cho Tống Tường để nhận key cho máy đó.
5. Ở lần mở đầu tiên, app liệt kê các quyền còn thiếu. Bạn xem lại được bảng này trong Cài đặt.

Onload kiểm tra bản mới mỗi lần mở. App có tiếng Việt và tiếng Anh.

## Giới hạn

- Xuất proxy từ file MXF cần gói [Pro Video Formats](https://support.apple.com/106396) miễn phí của Apple.
- App chép và kiểm tra được file RAW của ARRI và RED, nhưng không xem hay xuất proxy được từ các file đó.
- Xem và xuất proxy từ BRAW cần cài Blackmagic RAW hoặc DaVinci Resolve.
- Look chỉ dùng khi xem và xuất proxy. File gốc giữ nguyên.
- Thư viện clip đọc metadata máy quay từ file Sony. Máy hãng khác hiện ít thông tin hơn.

## Báo lỗi

Trong Onload, mở menu **Help** và chọn **Báo cáo lỗi…**. Bạn cũng có thể [tạo issue](https://github.com/tuongtong/onload-releases/issues).

Hình trong ảnh chụp là video mẫu do máy tạo.

## Giấy phép

Onload kèm một bản FFmpeg 8.1.2 rút gọn để nén DNxHD và DNxHR, theo giấy phép LGPL 2.1. Mã nguồn FFmpeg và script build được đính kèm ở bản phát hành.
