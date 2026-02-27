<h1 align="center">Moticons</h1>

<p align="center">
  <img src="https://img.shields.io/badge/N%E1%BB%81n%20t%E1%BA%A3ng-Android-green.svg">
  <img src="https://img.shields.io/badge/Ng%C3%B4n%20ng%E1%BB%AF-Java-orange.svg">
  <img src="https://img.shields.io/badge/Gi%E1%BA%A5y%20ph%C3%A9p-GPL%20v3-blue.svg">
</p>

<p align="center"><img src="https://github.com/javiersantos/Moticons/blob/master/app/src/main/ic_launcher-web.png" width="100" height="100"></p>
<p align="center"><b>Moticons</b> là ứng dụng Android đơn giản, dễ sử dụng và hiện đại để quản lý và sử dụng biểu tượng cảm xúc Nhật Bản (Kaomoji) với giao diện Material Design.</p>

<p align="center"><i>Sản phẩm của Phạm Lê Ngọc Sơn</i></p>

---

## Giới thiệu

**Moticons** là một ứng dụng Android được phát triển bởi **Phạm Lê Ngọc Sơn**, cho phép người dùng duyệt, quản lý và chia sẻ hơn 100 biểu tượng cảm xúc kiểu Nhật Bản (còn gọi là Kaomoji). Ứng dụng được xây dựng theo phong cách Material Design, mang đến trải nghiệm người dùng mượt mà và thân thiện.

Ví dụ các biểu tượng cảm xúc trong ứng dụng:
- `(╯°□°)╯︵ ┻━┻` — Lật bàn
- `ʕ•ᴥ•ʔ` — Gấu dễ thương
- `(◕‿◕)` — Vui vẻ
- `(ಥ_ಥ)` — Buồn bã

![Moticons](https://raw.githubusercontent.com/javiersantos/Moticons/master/Screenshots/header.png)

---

## Tính năng chính

- **Hơn 100 biểu tượng cảm xúc**: Bộ sưu tập phong phú các Kaomoji Nhật Bản.
- **Hệ thống Moticoins**: Kiếm Moticoins miễn phí để mở khóa các biểu tượng cảm xúc đặc biệt.
- **Phân loại theo danh mục**: Tích cực, Tiêu cực, Hài hước và Động vật.
- **Tìm kiếm thông minh**: Tìm kiếm biểu tượng theo từ khóa hoặc tên.
- **Chia sẻ dễ dàng**: Chia sẻ trực tiếp đến Telegram, WhatsApp, Twitter, và nhiều ứng dụng khác.
- **Sao chép nhanh**: Chạm vào biểu tượng để sao chép vào clipboard, dán ở bất kỳ đâu.
- **Material Design**: Giao diện đẹp mắt, hiện đại theo chuẩn thiết kế của Google.
- **Hướng dẫn sử dụng**: Màn hình giới thiệu tương tác cho người dùng mới.
- **Mua hàng trong ứng dụng**: Gỡ bỏ quảng cáo hoặc mở khóa tất cả biểu tượng.

---

## Yêu cầu hệ thống

| Thông số | Giá trị |
|---|---|
| Nền tảng | Android |
| Phiên bản Android tối thiểu | 4.0.3 (API 15 - Ice Cream Sandwich) |
| Phiên bản Android mục tiêu | 5.1 (API 22 - Lollipop) |
| Ngôn ngữ lập trình | Java |
| Công cụ build | Gradle |
| Phiên bản ứng dụng | 1.1.2 (mã phiên bản: 10) |

---

## Cấu trúc dự án

```
Moticons/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/javiersantos/moticons/
│   │   │   │   ├── activities/          # Các Activity chính
│   │   │   │   │   ├── MainActivity.java        # Màn hình chính
│   │   │   │   │   ├── AboutActivity.java       # Màn hình giới thiệu
│   │   │   │   │   ├── IntroActivity.java       # Hướng dẫn sử dụng
│   │   │   │   │   └── MoticoinsActivity.java   # Cửa hàng Moticoins
│   │   │   │   ├── adapters/            # Adapter cho RecyclerView
│   │   │   │   │   └── MoticonAdapter.java
│   │   │   │   ├── billing/             # Xử lý thanh toán trong ứng dụng
│   │   │   │   ├── slides/              # Các slide giới thiệu
│   │   │   │   ├── utils/               # Các tiện ích
│   │   │   │   │   ├── AppPreferences.java      # Lưu trữ cài đặt
│   │   │   │   │   ├── UtilsApp.java            # Tiện ích ứng dụng
│   │   │   │   │   ├── UtilsDialog.java         # Tiện ích hộp thoại
│   │   │   │   │   ├── UtilsMoticons.java       # Tiện ích Moticon
│   │   │   │   │   └── UtilsUI.java             # Tiện ích giao diện
│   │   │   │   ├── Keys.java            # Khóa API
│   │   │   │   ├── Moticon.java         # Model Moticon
│   │   │   │   ├── MoticonCategory.java # Danh mục Moticon
│   │   │   │   ├── MoticonKeywords.java # Từ khóa tìm kiếm
│   │   │   │   └── MoticonsApplication.java # Lớp Application
│   │   │   ├── res/                     # Tài nguyên
│   │   │   │   ├── layout/              # Giao diện XML
│   │   │   │   ├── values/              # Chuỗi, màu sắc, kích thước
│   │   │   │   ├── values-es/           # Bản dịch tiếng Tây Ban Nha
│   │   │   │   ├── drawable/            # Hình ảnh
│   │   │   │   ├── menu/               # Menu
│   │   │   │   └── mipmap-*/           # Biểu tượng ứng dụng
│   │   │   └── AndroidManifest.xml      # Cấu hình ứng dụng
│   │   └── androidTest/                 # Kiểm thử
│   ├── libs/                            # Thư viện bên ngoài (.jar)
│   ├── build.gradle                     # Cấu hình build module
│   └── proguard-rules.pro              # Quy tắc ProGuard
├── gradle/                              # Gradle Wrapper
├── build.gradle                         # Cấu hình build dự án
├── settings.gradle                      # Cài đặt Gradle
├── gradlew / gradlew.bat              # Script khởi chạy Gradle
├── LICENSE                              # Giấy phép GPL v3
└── README.md                            # Tài liệu hướng dẫn
```

---

## Công nghệ sử dụng

### Nền tảng & Công cụ build
- **Android SDK** (compileSdkVersion 22, buildToolsVersion 22.0.1)
- **Gradle** 1.3.0
- **Java** (JDK 7+)

### Thư viện Android chính thức
- **AppCompat v7** (22.2.1) — Hỗ trợ tương thích ngược
- **RecyclerView v7** (22.2.1) — Danh sách hiệu năng cao
- **CardView v7** (22.2.1) — Thẻ Material Design
- **Design Support Library** (22.2.1) — Thành phần Material Design
- **Google Play Services** (7.8.0) — Dịch vụ Google

### Thư viện bên thứ ba
| Thư viện | Phiên bản | Mô tả |
|---|---|---|
| [Secure Preferences](https://github.com/scottyab/secure-preferences) | 0.1.1 | Lưu trữ dữ liệu mã hóa an toàn |
| [Materialish Progress](https://github.com/pnikosis/materialish-progress) | 1.7 | Thanh tiến trình Material Design |
| [Material Drawer](https://github.com/mikepenz/MaterialDrawer) | 3.1.2 | Ngăn kéo điều hướng Material |
| [AppIntro](https://github.com/PaoloRotolo/AppIntro) | 3.1.0 | Màn hình giới thiệu ứng dụng |
| [CircularImageView](https://github.com/Pkmmte/CircularImageView) | 1.1 | Ảnh đại diện tròn |
| [RecyclerViewFastScroller](https://github.com/danoz73/RecyclerViewFastScroller) | 0.1.3 | Cuộn nhanh cho RecyclerView |

### Mạng quảng cáo
- **Google AdMob** — Quảng cáo banner và xen kẽ
- **Heyzap Ads SDK** (9.0.6) — Quảng cáo video để kiếm Moticoins

### Thanh toán trong ứng dụng
- **Google Play In-App Billing API v3** — Mua hàng và mở khóa tính năng

---

## Hướng dẫn cài đặt & Build

### Điều kiện tiên quyết
1. Cài đặt **Android Studio** (phiên bản mới nhất)
2. Cài đặt **Android SDK** với API Level 22
3. Cài đặt **Build Tools** phiên bản 22.0.1
4. Cài đặt **JDK 7** trở lên

### Các bước build

1. **Clone dự án**:
   ```bash
   git clone <đường-dẫn-repository>
   cd Moticons
   ```

2. **Mở dự án trong Android Studio**:
   - Chọn `File > Open`
   - Chọn thư mục `Moticons`
   - Đợi Gradle sync hoàn tất

3. **Cấu hình khóa API**:
   - Mở file `app/src/main/java/com/javiersantos/moticons/Keys.java`
   - Thay thế các khóa công khai bằng khóa của bạn

4. **Build ứng dụng**:
   ```bash
   ./gradlew assembleDebug
   ```

5. **Chạy trên thiết bị/giả lập**:
   - Kết nối thiết bị Android qua USB (bật chế độ nhà phát triển)
   - Hoặc tạo Android Virtual Device (AVD) trong Android Studio
   - Nhấn nút **Run** (▶) trong Android Studio

### Build bản Release
```bash
./gradlew assembleRelease
```
File APK sẽ được tạo tại: `app/build/outputs/apk/`

---

## Hướng dẫn sử dụng

### Sử dụng Moticon
1. Mở ứng dụng, duyệt danh sách biểu tượng cảm xúc
2. **Chạm** vào biểu tượng để sao chép vào clipboard
3. **Dán** biểu tượng vào bất kỳ ứng dụng nào (tin nhắn, mạng xã hội, v.v.)

### Chia sẻ Moticon
1. **Nhấn giữ** vào biểu tượng cảm xúc
2. Chọn ứng dụng để chia sẻ (Telegram, WhatsApp, Twitter, v.v.)

### Mở khóa Moticon đặc biệt
1. Kiếm **Moticoins** bằng cách xem video quảng cáo
2. Sử dụng Moticoins để mở khóa các biểu tượng đặc biệt
3. Hoặc mua gói mở khóa tất cả thông qua In-App Purchase

### Phân loại Moticon
- **Tích cực** (Positive): Biểu tượng vui vẻ, hạnh phúc
- **Tiêu cực** (Negative): Biểu tượng buồn, tức giận
- **Hài hước** (Funny): Biểu tượng hài hước, ngộ nghĩnh
- **Động vật** (Animal): Biểu tượng các con vật dễ thương

---

## Quyền ứng dụng (Permissions)

| Quyền | Mục đích |
|---|---|
| `INTERNET` | Tải quảng cáo và xử lý thanh toán |
| `ACCESS_NETWORK_STATE` | Kiểm tra kết nối mạng |
| `VIBRATE` | Phản hồi rung khi tương tác |
| `READ_PHONE_STATE` | Hỗ trợ dịch vụ quảng cáo |
| `BILLING` | Xử lý mua hàng trong ứng dụng |

---

## Tác giả

**Phạm Lê Ngọc Sơn**
- Vai trò: Nhà phát triển ứng dụng & Nhà thiết kế giao diện
- Sản phẩm: Moticons - Ứng dụng biểu tượng cảm xúc Nhật Bản

---

## Giấy phép

    Bản quyền 2025 Phạm Lê Ngọc Sơn

    Chương trình này là phần mềm tự do: bạn có thể phân phối lại và/hoặc
    sửa đổi nó theo các điều khoản của Giấy phép Công cộng GNU (GNU General
    Public License) do Tổ chức Phần mềm Tự do (Free Software Foundation)
    công bố, phiên bản 3 của Giấy phép, hoặc (tùy chọn của bạn) bất kỳ
    phiên bản nào mới hơn.

    Chương trình này được phân phối với hy vọng rằng nó sẽ hữu ích, nhưng
    KHÔNG CÓ BẤT KỲ BẢO HÀNH NÀO; thậm chí không có bảo hành ngụ ý về
    KHẢ NĂNG BÁN ĐƯỢC hoặc PHÙ HỢP CHO MỘT MỤC ĐÍCH CỤ THỂ. Xem Giấy
    phép Công cộng GNU để biết thêm chi tiết.

    Bạn sẽ nhận được một bản sao của Giấy phép Công cộng GNU cùng với
    chương trình này. Nếu không, xem <http://www.gnu.org/licenses/>.
