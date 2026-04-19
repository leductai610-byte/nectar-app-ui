# 🥕 Nectar App - React Native UI & Logic (Full Part 1, 2 & 3)

Dự án phát triển ứng dụng mua sắm thực phẩm sạch Nectar (Online Groceries). Báo cáo này tổng hợp toàn bộ quá trình xây dựng từ giao diện cơ bản (UI Clone) đến xử lý luồng dữ liệu động (Data Flow) và quản lý trạng thái toàn cục (Global State).

## 🧑‍💻 Thông tin sinh viên
* **Họ và tên:** Lê Đức Tài
* **Mã sinh viên:** 23810310296
* **Công nghệ sử dụng:** React Native, Expo, React Navigation, Context API.

## 🌟 Kỹ thuật & Logic nổi bật (Advanced Features)
Dự án không chỉ dừng ở mức dựng giao diện mà còn tập trung vào xử lý logic nghiệp vụ thực tế:
* **Global State Management (Context API):** Xây dựng `CartContext` làm "nhà kho" trung tâm. Cho phép người dùng thêm sản phẩm vào giỏ hàng từ trang `Home` hoặc `Search` và tự động cập nhật số lượng, tổng tiền bên trang `Cart`.
* **Dynamic Search & Filter:** Tách dữ liệu ra file `data.js` chuẩn JSON. Sử dụng các hàm JavaScript mảng (`.filter()`, `.includes()`, `toLowerCase()`) để tìm kiếm sản phẩm theo thời gian thực (Real-time search).
* **Route Params:** Truyền dữ liệu xuyên màn hình (Pass parameters). Ví dụ: Truyền thông tin địa chỉ từ màn `Select Location` qua `Login` và in thẳng lên Header của màn `Home`.
* **UI/UX:** Tích hợp Modal Bottom Sheet cho màn hình Filter, sử dụng Grid System tự tính toán kích thước (Dimensions) để hiển thị danh sách sản phẩm cân đối trên mọi màn hình.

## 📱 Danh sách 16 màn hình đã hoàn thiện

### 1. Luồng Xác thực & Chào mừng (Auth Stack)
| Splash & Onboard | Sign In & Social | Phone & OTP | Location & Login |
| :---: | :---: | :---: | :---: |
| ![Splash](./assets/splash.jpg) | ![SignIn](./assets/signin.jpg) | ![Verification](./assets/verification.jpg) | ![Login](./assets/login.jpg) |
| ![Onboard](./assets/onboard.jpg) | ![SignUp](./assets/signup.jpg) | ![Number](./assets/number.jpg) | ![Location](./assets/location.jpg) |

### 2. Giao diện Cửa hàng (Main App)
| Home (Shop) | Explore Grid | Beverages | Product Detail |
| :---: | :---: | :---: | :---: |
| ![Home](./assets/home.jpg) | ![Explore](./assets/explore.jpg) | ![Beverages](./assets/beverages.jpg) | ![Detail](./assets/detail.jpg) |

### 3. Tìm kiếm & Quản lý Giỏ hàng (Logic Focus)
| Search Real-time | Filter Modal | My Cart (Context) | Favorites |
| :---: | :---: | :---: | :---: |
| ![Search](./assets/search.jpg) | ![Filter](./assets/filter.jpg) | ![Cart](./assets/cart.jpg) | ![Favorite](./assets/favorite.jpg) |
