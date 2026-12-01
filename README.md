# Tech-Cart — Giao diện thương mại điện tử thiết bị số

Frontend của một nền tảng bán thiết bị công nghệ: duyệt sản phẩm theo biến thể cấu hình,
giỏ hàng, thanh toán Stripe, và khu vực quản trị cho nhân viên / admin.

> Repo này chứa **tầng giao diện**. Backend REST API nằm ở dịch vụ riêng, cấu hình qua
> biến môi trường `REACT_APP_API_URL`.

## Công nghệ

| Mảng | Thư viện |
|---|---|
| UI | React 19, React Router 7, Bootstrap 5, AOS |
| Thanh toán | `@stripe/stripe-js` |
| Trạng thái | React Context API |
| Biểu đồ | Chart.js + react-chartjs-2 |
| Đa ngôn ngữ | JSON locales (`vi`, `en`) |
| Chống bot | `react-google-recaptcha` |
| Xuất báo cáo | `xlsx` |
| Triển khai | Docker + nginx |

## Cấu trúc

```
src/
├── pages/          Home, Products, Detail, Cart, Checkout,
│                   my-orders, admin, nhanvien, About, Contact
├── context/        AuthContext, CartContext, OrderContext,
│                   BadgeContext, LanguageContext
├── components/     Navbar, Footer, LanguageSwitcher
└── locales/        vi.json, en.json
```

State được tách theo **Context** thay vì dồn vào một store chung: giỏ hàng, phiên đăng nhập,
đơn hàng và ngôn ngữ độc lập nhau, nên thay đổi một mảng không kéo theo render lại toàn bộ cây.

## Phân quyền giao diện

Ba nhóm người dùng có luồng riêng:

- **Khách hàng** — duyệt, lọc theo cấu hình, giỏ hàng, thanh toán, theo dõi đơn (`my-orders`)
- **Nhân viên** (`nhanvien`) — xử lý đơn hàng
- **Quản trị** (`admin`) — thống kê doanh thu bằng Chart.js, xuất báo cáo Excel

## Chạy local

```bash
npm install
cp .env.example .env     # điền REACT_APP_API_URL và khoá Stripe publishable
npm start                # http://localhost:3000
```

Chạy bằng Docker:

```bash
docker compose up -d     # nginx phục vụ bản build tĩnh
```

## Biến môi trường

Xem [`.env.example`](.env.example). Chỉ dùng khoá Stripe **publishable** (`pk_...`) ở
frontend — khoá secret (`sk_...`) phải nằm ở backend, không bao giờ đưa vào bundle trình duyệt.
