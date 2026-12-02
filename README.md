# Aurora Lounge — Ứng dụng Android Bếp KDS & Quản lý Sơ đồ Bàn

> **Ứng dụng Android Native** chuyên dụng cho Bếp (Kitchen Display System - KDS), Phục vụ và Quản lý trong **Hệ sinh thái Nhà hàng Thông minh Aurora** — đồng bộ thời gian thực qua Firebase Cloud Firestore với nền tảng Web Gọi Món QR & POS ([Aurora-QR-Web](https://github.com/vmhuong/Aurora-QR-Web)).

[![Platform: Android](https://img.shields.io/badge/Platform-Android-3DDC84.svg?logo=android&logoColor=white)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Language-Kotlin-7F52FF.svg?logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Jetpack Compose](https://img.shields.io/badge/UI-Jetpack%20Compose%20%26%20Material%203-4285F4.svg?logo=jetpackcompose&logoColor=white)](https://developer.android.com/jetpack/compose)
[![Firebase](https://img.shields.io/badge/Firebase-Firestore%20%26%20Auth-orange.svg?logo=firebase&logoColor=white)](https://firebase.google.com/)
[![Release APK](https://img.shields.io/badge/Release%20APK-3.81%20MB%20(R8%20Optimized)-success)](#tối-ưu-hóa-hiệu-năng--đóng-gói-release)
[![Companion Web](https://img.shields.io/badge/Web%20POS-Aurora--QR--Web-FFCA28?logo=firebase&logoColor=black)](https://github.com/vmhuong/Aurora-QR-Web)

---

## 1. Tổng quan & Điểm nhấn Kỹ thuật (Dành cho Nhà tuyển dụng)

Ứng dụng được xây dựng bằng **Kotlin + Jetpack Compose (Material 3)** theo kiến trúc **MVVM + Repository Pattern**, tối ưu cho cả Máy tính bảng đặt tại quầy Bếp (`3–4 cột`) lẫn Điện thoại của nhân viên phục vụ (`1–2 cột`).

### Các bài toán kỹ thuật nổi bật đã giải quyết
1. **Xử lý lệch đồng hồ thiết bị thật (Clock-Skew Resilient Timer):**
   * Máy tính bảng/POS Android thực tế có thể bị lệch giờ hệ thống so với server. Xây dựng [`NetworkTimeProvider`](app/src/main/java/com/example/qrorderkitchen/utils/NetworkTimeProvider.kt) tự động đồng bộ giờ mạng (HTTP `HEAD`) và tự hiệu chỉnh độ lệch theo timestamp của đơn hàng Firestore, kết hợp bộ đếm nhịp `10 giây` (`LaunchedEffect`) ngay trong từng thẻ đơn KDS để thời gian trôi qua (`1p trước`, `15p trước`...) luôn cập nhật thời gian thực và cảnh báo đỏ khi đơn trễ $\ge 15$ phút.
2. **Tối ưu hóa kích thước & hiệu năng bản Release (`-89.5%` dung lượng):**
   * Cấu hình **R8 Code Shrinking, Resource Shrinking & ProGuard rules** bảo toàn chính xác Firestore Data Models (`@PropertyName`, `@ServerTimestamp`), rút gọn kích thước file cài đặt từ **36.38 MB (Debug)** xuống còn **3.81 MB (Release)**.
3. **Đồng bộ & Tách món Combo đa tầng:**
   * Khách đặt 1 Combo trên Web $\rightarrow$ KDS tự động hiển thị danh sách món con, lọc bỏ các thông số mặc định gây nhiễu (`100% đường`, `100% đá`, phụ thu giá tiền) để đầu bếp tập trung vào nguyên liệu chế biến và gạch từng món đã xong.
4. **Phân quyền RBAC & Bảo mật PIN SHA-256:**
   * Xác thực qua **Firebase Auth** kết hợp băm mã PIN một chiều **SHA-256 + Salt**, tự động giải phóng khóa bàn khi kết thúc phiên qua `SessionCleanupService`.

---

## 2. Tính năng Chính

1. **Màn hình Bếp Thời gian thực (KDS — `KdsScreen.kt`):**
   * Sắp xếp đơn theo nguyên tắc **FIFO** (đơn vào trước xử lý trước).
   * Điều chỉnh linh hoạt lưới hiển thị (`2 / 3 / 4 cột` trên Tablet, `1 / 2 cột` trên Mobile), bật/tắt chuông báo đơn mới đồng bộ toàn app qua `SoundManager`.
   * Chuyển trạng thái đơn mượt mà: `Chờ bếp` $\rightarrow$ `Đang nấu` $\rightarrow$ `Ra món xong`, gạch từng món lẻ đã hoàn tất.
2. **Sơ đồ bàn trực quan (`FloorPlanScreen.kt`):**
   * Lưới bàn sắp xếp tự nhiên (`A1–C4`), hiển thị đồng hồ mở bàn thời gian thực và 6 trạng thái màu sắc: `Trống`, `Chờ món`, `Đang nấu`, `Đang ăn`, `Cần hỗ trợ`, `Thanh toán`.
   * Hỗ trợ **Chuyển toàn bộ bàn** hoặc **Tách chuyển từng món** (`SplitTransferDialog.kt`) đồng bộ tức thời với Web khách hàng và Web Thu ngân.
3. **Khóa món hết hàng (`DishManageScreen.kt`):**
   * Quản lý/Bếp chạm 1 lần để khóa hoặc mở bán lại món hết nguyên liệu; Web khách hàng cập nhật nhãn *"Hết hàng"* ngay lập tức.

---

## 3. Tối ưu hóa Hiệu năng & Đóng gói Release

| Chỉ số | Bản Debug | Bản Release (Production) | Cải thiện |
| :--- | :---: | :---: | :--- |
| **Dung lượng APK** | `36.38 MB` | **`3.81 MB`** | **Giảm ~89.5%** |
| **Tối ưu mã nguồn** | Không bật | **R8 Minify + Tree-shaking** | Loại bỏ code/thư viện thừa |
| **Thu gọn tài nguyên** | Không bật | **`isShrinkResources = true`** | Tối ưu RAM thiết bị POS |

---

## 4. Kiến trúc & Công nghệ Sử dụng

* **Ngôn ngữ:** Kotlin
* **UI Toolkit:** Jetpack Compose, Material Design 3
* **Kiến trúc:** MVVM (`AuroraViewModel`, `AuthViewModel`) + Repository (`AuroraRepository`, `AuthRepository`)
* **Bất đồng bộ:** Kotlin Coroutines, `StateFlow`, `SharedFlow`
* **Backend & Auth:** Firebase Firestore (Snapshot Listeners), Firebase Authentication, DataStore Preferences
* **Build System:** Gradle Kotlin DSL (`build.gradle.kts`), R8/ProGuard

---

## 5. Cấu trúc Thư mục Mã nguồn

```text
app/src/main/java/com/example/qrorderkitchen/
├── data/
│   ├── local/          # UserPreferencesRepository (DataStore)
│   ├── models/         # StaffModel & phân quyền vai trò (Manager, Kitchen, Waiter)
│   └── repository/     # AuroraRepository, AuthRepository (Firestore + SHA-256 PIN)
├── models/             # Order, OrderItem, TableModel, Dish, Voucher, Customer
├── service/            # SessionCleanupService (dọn khóa bàn khi thoát phiên)
├── ui/
│   ├── auth/           # LoginScreen
│   ├── components/     # LuxuryTopBar, DishDetailDialog, ThermalReceiptDialog, CapsuleToast
│   ├── customer/       # Giao diện hỗ trợ khách tại bàn (Menu, Cart, LiveTracking)
│   ├── staff/          # KdsScreen, FloorPlanScreen, DishManageScreen, SplitTransferDialog
│   ├── theme/          # Bảng màu Aurora Gold, Typography, Material 3 Theme
│   └── viewmodel/      # AuroraViewModel, AuthViewModel
└── utils/              # NetworkTimeProvider, SoundManager, TableUtils, CurrencyUtils
```

---

## 6. Hướng dẫn Cài đặt & Build

### Bước 1: Clone dự án
```bash
git clone https://github.com/vmhuong/Aurora-Kds-Android.git
cd Aurora-Kds-Android
```

### Bước 2: Cấu hình Firebase
1. Tạo ứng dụng Android trên [Firebase Console](https://console.firebase.google.com/) với Package Name `com.example.qrorderkitchen`.
2. Tải `google-services.json` đặt vào `app/google-services.json` *(tham khảo `app/google-services.json.example`)*.

### Bước 3: Build & Chạy ứng dụng
* Mở dự án bằng **Android Studio** và bấm **Run**, hoặc build file APK Release tối ưu hóa R8 bằng lệnh:
```bash
./gradlew assembleRelease
```
File APK tối ưu sẽ được xuất tại: `app/build/outputs/apk/release/app-release.apk`.

---

## 7. Dự án Liên kết trong Hệ sinh thái

* **Web Gọi Món QR & Quản Trị POS:** [vmhuong/Aurora-QR-Web](https://github.com/vmhuong/Aurora-QR-Web)
* **Web Demo Live:** [https://qr-ordering-system-1b7d4.web.app](https://qr-ordering-system-1b7d4.web.app)
