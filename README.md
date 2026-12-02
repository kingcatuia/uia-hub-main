# WRONG FLOOR – bản cài đặt Android (APK)

Game kinh dị khám phá góc nhìn thứ nhất, chơi hoàn toàn offline.
Gói `com.uiacat.wrongfloor`, yêu cầu Android 7.0 trở lên.

> Nhánh này chỉ chứa tệp APK để tải trực tiếp trên điện thoại, không phải mã nguồn.

## Bản mới nhất: 1.0.2 (versionCode 3) – nên dùng

| Tệp | Dành cho | Dung lượng |
|---|---|---|
| [WrongFloor-1.0.2-universal.apk](https://raw.githubusercontent.com/kingcatuia/uia-hub-main/wrongfloor-downloads/WrongFloor-1.0.2-universal.apk) | Mọi điện thoại Android (cả 64-bit lẫn 32-bit) | 55.085.883 byte |
| [WrongFloor-1.0.2-arm64.apk](https://raw.githubusercontent.com/kingcatuia/uia-hub-main/wrongfloor-downloads/WrongFloor-1.0.2-arm64.apk) | Điện thoại 64-bit (arm64-v8a), hầu hết máy hiện nay | 29.170.332 byte |

## Bản cũ: 1.0.1 (versionCode 2)

Giữ lại nguyên vẹn để các liên kết đã gửi trước đó vẫn đúng.

| Tệp | Dành cho | Dung lượng |
|---|---|---|
| [WrongFloor-universal.apk](https://raw.githubusercontent.com/kingcatuia/uia-hub-main/wrongfloor-downloads/WrongFloor-universal.apk) | Mọi điện thoại Android | 55.081.787 byte |
| [WrongFloor-arm64.apk](https://raw.githubusercontent.com/kingcatuia/uia-hub-main/wrongfloor-downloads/WrongFloor-arm64.apk) | Điện thoại 64-bit (arm64-v8a) | 29.170.332 byte |

Mọi tệp là APK nguyên bản: không nén ZIP, không chia nhỏ, không đổi đuôi.

## Có gì mới

- **1.0.2**: bảng Cài đặt được thu gọn để vừa màn hình điện thoại (trước đó nút XONG bị cắt ở đáy); mọi bảng giao diện tự thu nhỏ nếu quá cao; đoạn chữ dài trong màn hình truyện tự giảm cỡ chữ cho vừa.
- **1.0.1**: sửa lỗi bố cục khiến các nút điều khiển cảm ứng và dòng thoại bị đặt ngoài màn hình.

## Kiểm tra toàn vẹn

SHA-256 của từng tệp nằm trong `SHA256SUMS.txt`. Trên máy tính, đặt các tệp APK cạnh tệp này rồi chạy:

```
sha256sum -c SHA256SUMS.txt
```

Chứng chỉ ký của mọi APK ở đây (SHA-256): `4fa0cebb2527a954a9b6ea059c68ae27cc86e8d4741d184eea72635a8f0fd2ba`

## Cài đặt

1. Mở liên kết ở trên bằng trình duyệt trên điện thoại và tải tệp `.apk`.
2. Mở tệp vừa tải. Nếu Android hỏi, cho phép trình duyệt "Cài ứng dụng không rõ nguồn".
3. Có thể cài đè lên bản cũ (1.0.0, 1.0.1) vì cùng chứng chỉ ký.
