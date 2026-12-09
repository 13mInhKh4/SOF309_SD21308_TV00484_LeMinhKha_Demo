# TÀI LIỆU TEST CASE (`testcase.md`)

> **Sinh viên:** Lê Minh Kha - TV00484 - SD21308. **Đề tài:** Mini Shop (Servlet - JSP). Test case được thiết kế dựa trên `BUSINESS_RULES.md` và áp dụng phân vùng tương đương, giá trị biên và negative test.

> Cột **Trạng thái** để *Chưa chạy* và sẽ được cập nhật Pass/Fail theo kết quả chạy thật. Kết quả mong đợi (Expected) viết **theo đặc tả `BUSINESS_RULES.md`**, không theo hành vi hiện tại của code.

---

## 1. Phần JUnit 5 — Unit Test (Tầng `Service`)
*Phạm vi: `AuthService`, `ProductService`, `DiscountService`.*

| Mã TC | Tên Test Case | Class / Method đích | Input | Expected Result | Trạng thái (Pass/Fail) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TC_JU_01 | Không giảm giá khi mua 4 sản phẩm (biên trên 0%) | `DiscountService.calculateFinalPrice` | `price=100000, qty=4, coupon=""` | `400000` | Chưa chạy |
| TC_JU_02 | Giảm 5% khi mua đúng 5 sản phẩm (biên dưới 5%) | `DiscountService.calculateFinalPrice` | `price=100000, qty=5, coupon=null` | `475000` | Chưa chạy |
| TC_JU_03 | Giảm 5% khi mua 9 sản phẩm (biên trên 5%) | `DiscountService.calculateFinalPrice` | `price=100000, qty=9, coupon=""` | `855000` | Chưa chạy |
| TC_JU_04 | Giảm 10% khi mua đúng 10 sản phẩm (biên dưới 10%) | `DiscountService.calculateFinalPrice` | `price=100000, qty=10, coupon=""` | `900000` | Chưa chạy |
| TC_JU_05 | Đầu vào không hợp lệ: đơn giá hoặc số lượng không dương (`@ParameterizedTest`) | `DiscountService.calculateFinalPrice` | `(0,1)`, `(-1,1)`, `(100000,0)`, `(100000,-5)` | Ném `IllegalArgumentException` | Chưa chạy |
| TC_JU_06 | Mã giảm giá không tồn tại | `DiscountService.calculateFinalPrice` | `price=600000, qty=1, coupon="ABC"` | Ném `IllegalArgumentException` ("Ma giam gia khong hop le") | Chưa chạy |
| TC_JU_07 | `SALE10` hợp lệ: afterBulk 600.000 ≥ 500.000, giảm thêm 10% | `DiscountService.calculateFinalPrice` | `price=200000, qty=3, coupon="SALE10"` | `540000` | Chưa chạy |
| TC_JU_08 | `SALE10` biên: afterBulk đúng 500.000 vẫn được giảm 10% | `DiscountService.calculateFinalPrice` | `price=500000, qty=1, coupon="sale10"` | `450000` | Chưa chạy |
| TC_JU_09 | `SALE10` giảm tối đa 100.000đ | `DiscountService.calculateFinalPrice` | `price=2000000, qty=1, coupon="SALE10"` | `1900000` | Chưa chạy |
| TC_JU_10 | `VIP50K` hợp lệ: giảm thẳng 50.000đ | `DiscountService.calculateFinalPrice` | `price=600000, qty=1, coupon="VIP50K"` | `550000` | Chưa chạy |
| TC_JU_11 | `SALE10`: subtotal 500.000 nhưng afterBulk 475.000 < 500.000 thì KHÔNG được giảm thêm (BR-DISC-03) | `DiscountService.calculateFinalPrice` | `price=100000, qty=5, coupon="SALE10"` | `475000` | Chưa chạy |
| TC_JU_12 | `VIP50K`: afterBulk 475.000 < 500.000 thì KHÔNG được giảm thêm (BR-DISC-03) | `DiscountService.calculateFinalPrice` | `price=100000, qty=5, coupon="VIP50K"` | `475000` | Chưa chạy |
| TC_JU_13 | Đăng nhập hợp lệ | `AuthService.login` | `admin / Admin@123` | Trả về user `admin` | Chưa chạy |
| TC_JU_14 | Đăng nhập tài khoản bị khóa | `AuthService.login` | `lockeduser / Lock@123` | Ném `IllegalStateException` | Chưa chạy |
| TC_JU_15 | Đăng nhập sai: sai mật khẩu, sai hoa/thường, thiếu tên, thiếu mật khẩu (`@ParameterizedTest`) | `AuthService.login` | `(admin, admin@123)`, `(admin, "")`, `("", Admin@123)`, `(null, null)`, `(ghost, Abc12345)` | Ném `IllegalArgumentException` | Chưa chạy |
| TC_JU_16 | Đăng ký hợp lệ: role `USER`, `active=true` | `AuthService.register` | `newuser01, new01@fpt.edu.vn, Abc123, Abc123` | Trả về user mới có `role=USER`, `active=true` | Chưa chạy |
| TC_JU_17 | Đăng ký: biên độ dài username (`@ParameterizedTest`) | `AuthService.register` | `abc` (3), `abcd` (4), `20 ký tự`, `21 ký tự`, `ab cd`, `ab-cd` | 3, 21 ký tự và ký tự lạ bị ném `IllegalArgumentException`; 4 và 20 ký tự hợp lệ | Chưa chạy |
| TC_JU_18 | Đăng ký: biên mật khẩu (`@ParameterizedTest`) | `AuthService.isValidPassword` | `Ab1de` (5), `Ab1def` (6), `20 ký tự`, `21 ký tự`, `abc123`, `Abcdef` | 5, 21, thiếu chữ hoa, thiếu số: `false`; 6 và 20 hợp lệ: `true` | Chưa chạy |
| TC_JU_19 | Đăng ký trùng username (không phân biệt hoa/thường) hoặc trùng email | `AuthService.register` | `ADMIN` hoặc email `admin@minishop.vn` | Ném `IllegalArgumentException` | Chưa chạy |
| TC_JU_20 | Thêm sản phẩm hợp lệ, mã được viết hoa | `ProductService.create` | `code="sp100", name="Chuot", price=150000, qty=10, category="Phu kien"` | Mã lưu là `SP100`, số sản phẩm tăng thêm 1 | Chưa chạy |
| TC_JU_21 | Thêm sản phẩm sai ràng buộc: biên tên, giá, tồn kho (`@ParameterizedTest`) | `ProductService.create` | Tên 2 ký tự; giá `0`; giá `1000000001`; tồn `-1`; tồn `10001`; danh mục rỗng; mã rỗng | Ném `IllegalArgumentException` | Chưa chạy |
| TC_JU_22 | Thêm sản phẩm trùng mã (không phân biệt hoa/thường) | `ProductService.create` | `code="sp001"` khi đã có `SP001` | Ném `IllegalArgumentException` | Chưa chạy |
| TC_JU_23 | Cập nhật sản phẩm, giữ nguyên mã của chính nó | `ProductService.update` | Sửa tên của `SP001`, giữ `code=SP001` | Cập nhật thành công, không báo trùng mã | Chưa chạy |
| TC_JU_24 | Xóa sản phẩm tồn tại / không tồn tại | `ProductService.delete` | `id` có sẵn; `id=9999` | `true`; `false` | Chưa chạy |
| TC_JU_25 | Tìm kiếm theo mã, tên, danh mục (không phân biệt hoa/thường) và từ khóa rỗng | `ProductService.search` | `keyword="sp001"`, `"PHU KIEN"`, `""`, `"zzz"` | Lọc đúng; từ khóa rỗng trả về toàn bộ (4); `"zzz"` trả về danh sách rỗng | Chưa chạy |

**Tổng JUnit: 25 test case** (yêu cầu tối thiểu 12).

---

## 2. Phần TestNG — Servlet / Integration & Group Test (Tầng `Servlet`)
*Phạm vi: `LoginServlet`, `RegisterServlet`, `ProductServlet` (dùng mock `HttpServletRequest`, `HttpServletResponse`, `HttpSession`, `RequestDispatcher`).*

| Mã TC | Tên Test Case | Class / Method đích | Group | Input | Expected Result | Trạng thái (Pass/Fail) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| TC_TN_01 | Đăng nhập hợp lệ chuyển sang `/products`, lưu session | `LoginServlet.doPost` | smoke | `admin / Admin@123` | `session.setAttribute("currentUser", ...)` và `sendRedirect(ctx + "/products")` | Chưa chạy |
| TC_TN_02 | Đăng nhập sai mật khẩu quay lại trang đăng nhập | `LoginServlet.doPost` | smoke | `admin / sai` | Gắn `error`, `forward` tới `login.jsp`, không có redirect | Chưa chạy |
| TC_TN_03 | Đăng nhập tài khoản bị khóa | `LoginServlet.doPost` | regression | `lockeduser / Lock@123` | `error` = "Tai khoan da bi khoa", `forward` tới `login.jsp` | Chưa chạy |
| TC_TN_04 | Mở trang đăng nhập sau khi đăng ký thành công | `LoginServlet.doGet` | regression | `registered=true` | Gắn `success`, `forward` tới `login.jsp` | Chưa chạy |
| TC_TN_05 | Đăng ký hợp lệ chuyển sang `/login?registered=true` | `RegisterServlet.doPost` | smoke | `newuser02 / new02@fpt.edu.vn / Abc123 / Abc123` | `sendRedirect(ctx + "/login?registered=true")` | Chưa chạy |
| TC_TN_06 | Đăng ký xác nhận mật khẩu không khớp | `RegisterServlet.doPost` | regression | `password=Abc123, confirm=Abc124` | `error` = "Xac nhan mat khau khong khop", `forward` tới `register.jsp` | Chưa chạy |
| TC_TN_07 | Đăng ký trùng username | `RegisterServlet.doPost` | regression | `username=admin` | `error` = "Username da ton tai", `forward` tới `register.jsp` | Chưa chạy |
| TC_TN_08 | Truy cập danh sách sản phẩm khi chưa đăng nhập (BR-PROD-01) | `ProductServlet.doGet` | smoke | Không có session | `sendRedirect(ctx + "/login")` | Chưa chạy |
| TC_TN_09 | Thêm sản phẩm khi chưa đăng nhập (BR-PROD-01) | `ProductServlet.doPost` | regression | Không có session, dữ liệu sản phẩm hợp lệ | `sendRedirect(ctx + "/login")` và không tạo sản phẩm | Chưa chạy |
| TC_TN_10 | Thêm sản phẩm hợp lệ khi đã đăng nhập | `ProductServlet.doPost` | regression | `code=SP200, name=Ban phim, price=300000, quantity=5, category=Phu kien` | `success` = "Them san pham thanh cong!", `forward` tới `products.jsp` | Chưa chạy |
| TC_TN_11 | Thêm sản phẩm với giá không phải số | `ProductServlet.doPost` | regression | `price="abc"` | `error` = "Gia hoac so luong phai la so hop le" | Chưa chạy |
| TC_TN_12 | Xóa sản phẩm: tồn tại / không tồn tại | `ProductServlet.doGet` | regression | `action=delete&id=1`; `id=9999` | `success` "Xoa san pham thanh cong!"; `error` "Khong tim thay san pham de xoa" | Chưa chạy |

**Tổng TestNG: 12 test case**, trong đó **4 test case thuộc group `smoke`** (yêu cầu tối thiểu 8 và ít nhất 3 `smoke`).

---

## 3. Phần Selenium — E2E UI Automation Test (Các trang `JSP`)
*Phạm vi: Đăng ký (`/register`), Đăng nhập (`/login`), CRUD và tìm kiếm Sản phẩm (`/products`). Cần bật `AppServer` ở `http://localhost:8080`.*

| Mã TC | Tên Test Case | Trang / Page Object | Các bước thực hiện | Expected Result | Trạng thái (Pass/Fail) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TC_SE_01 | Đăng ký thành công | `RegisterPage` | Mở `/register`, nhập `seuser01`, `seuser01@fpt.edu.vn`, `Abc123`, `Abc123`, bấm `#btn-register` | Chuyển sang `/login?registered=true`, thấy `#success-msg` | Chưa chạy |
| TC_SE_02 | Đăng ký mật khẩu xác nhận không khớp | `RegisterPage` | Nhập mật khẩu `Abc123`, xác nhận `Abc124`, bấm `#btn-register` | Ở lại `/register`, `#error-msg` hiện "Xac nhan mat khau khong khop" | Chưa chạy |
| TC_SE_03 | Đăng ký trùng username `admin` | `RegisterPage` | Nhập `admin`, email mới, mật khẩu hợp lệ, bấm `#btn-register` | `#error-msg` hiện "Username da ton tai" | Chưa chạy |
| TC_SE_04 | Đăng nhập thành công | `LoginPage` | Nhập `admin`, `Admin@123`, bấm `#btn-login` | Chuyển sang `/products`, `#welcome-user` hiện tên `admin` | Chưa chạy |
| TC_SE_05 | Đăng nhập sai mật khẩu | `LoginPage` | Nhập `admin`, `sai`, bấm `#btn-login` | Ở lại `/login`, `#error-msg` hiện "Mat khau khong chinh xac" | Chưa chạy |
| TC_SE_06 | Đăng nhập tài khoản bị khóa | `LoginPage` | Nhập `lockeduser`, `Lock@123`, bấm `#btn-login` | `#error-msg` hiện "Tai khoan da bi khoa" | Chưa chạy |
| TC_SE_07 | Thêm sản phẩm hợp lệ | `ProductPage` | Đăng nhập, nhập `SP300`, `Tai nghe`, `250000`, `8`, `Phu kien`, bấm `#btn-save` | `#success-msg` "Them san pham thanh cong!", `#product-table` có dòng `SP300` | Chưa chạy |
| TC_SE_08 | Thêm sản phẩm với giá bằng 0 | `ProductPage` | Nhập đủ dữ liệu, giá `0`, bấm `#btn-save` | `#error-msg` hiện "Gia san pham phai lon hon 0 va <= 1 ty" | Chưa chạy |
| TC_SE_09 | Tìm kiếm sản phẩm theo từ khóa | `ProductPage` | Nhập `SP001` vào `#search-input`, bấm `#btn-search` | Bảng chỉ còn các dòng chứa `SP001` | Chưa chạy |
| TC_SE_10 | Cập nhật sản phẩm (bấm Sửa, đổi tên, Lưu) | `ProductPage` | Bấm `#btn-edit-<id>` của `SP001`, đổi tên thành `Ten moi`, bấm `#btn-save` | `#success-msg` "Cap nhat san pham thanh cong!", tên mới hiện trong bảng | Chưa chạy |
| TC_SE_11 | Xóa sản phẩm | `ProductPage` | Bấm `#btn-delete-<id>` của sản phẩm vừa thêm | `#success-msg` "Xoa san pham thanh cong!", dòng biến mất khỏi bảng | Chưa chạy |
| TC_SE_12 | Đăng xuất và không vào được `/products` | `ProductPage`, `LoginPage` | Đăng nhập, bấm `#btn-logout`, mở lại `/products` | Về `/login` cả hai lần | Chưa chạy |

**Tổng Selenium: 12 test case** (Đăng ký 3, Đăng nhập 3, CRUD và tìm kiếm 5, Đăng xuất 1; yêu cầu tối thiểu 8, trong đó Đăng ký ≥ 2, Đăng nhập ≥ 2, CRUD ≥ 4).

---

## 4. Tổng hợp và các case dự kiến phát hiện lệch đặc tả

| Phần | Số test case |
| :--- | :---: |
| JUnit 5 | 25 |
| TestNG | 12 |
| Selenium | 12 |
| **Tổng** | **49** |

Khi đọc code, có 3 chỗ hành vi của code **khác** với `BUSINESS_RULES.md`. Các test case tương ứng được viết theo đặc tả, nên **dự kiến Fail** và phải xác nhận bằng cách chạy thật:

| Test case | Đặc tả | Nghi vấn trong code |
| :--- | :--- | :--- |
| TC_JU_11, TC_JU_12 | BR-DISC-03: so sánh ngưỡng 500.000 với số tiền **sau giảm theo số lượng** (`afterBulk`) | `DiscountService` so sánh với `subtotal` (trước giảm) |
| TC_TN_09 | BR-PROD-01: mọi thao tác `GET`, `POST` trên `/products` phải đăng nhập | `ProductServlet.doPost` không kiểm tra đăng nhập |
| TC_SE_10 | Cập nhật sản phẩm phải báo "Cap nhat san pham thanh cong!" | Form `products.jsp` gửi trường `productId`, còn `ProductServlet.doPost` đọc tham số `id` nên thao tác Sửa bị xử lý như Thêm mới |

> Trạng thái cuối cùng của các case trên (Pass/Fail) chỉ được ghi sau khi chạy thật; đây là các lệch đặc tả cần báo cáo trung thực.
