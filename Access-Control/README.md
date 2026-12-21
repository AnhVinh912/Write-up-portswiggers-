# PortSwigger Web Security Academy – Access Control Vulnerabilities

Writeup các lab thuộc chủ đề **Access control vulnerabilities** trên PortSwigger Web Security Academy.

| # | Lab | Kỹ thuật |
|---|-----|----------|
| 1 | [URL-based access control can be circumvented](#1-lab-url-based-access-control-can-be-circumvented) | Header `X-Original-URL` ghi đè path |
| 2 | [Method-based access control can be circumvented](#2-lab-method-based-access-control-can-be-circumvented) | Đổi HTTP method `POST` → `GET` |
| 3 | [Multi-step process with no access control on one step](#3-lab-multi-step-process-with-no-access-control-on-one-step) | Gửi thẳng bước xác nhận |
| 4 | [Referer-based access control](#4-lab-referer-based-access-control) | Giả mạo header `Referer` |

> Thay `LAB-ID` bằng ID lab của bạn. Tài khoản cung cấp sẵn: `administrator:admin` (admin) và `wiener:peter` (user thường).

---

## 1. Lab: URL-based access control can be circumvented

### Phân tích

Truy cập thử trang `/admin` thì response trả về **403 Forbidden**. Mô tả lab cho biết back-end có hỗ trợ header `X-Original-URL`, trong khi front-end chỉ chặn dựa trên URL trong request line. Vì vậy ta thử gửi request tới `/` kèm `X-Original-URL: /admin` — trang web trả về trang admin chứa danh sách người dùng cùng chức năng xóa.

![Truy cập admin panel qua X-Original-URL](images/image1.png)

### Khai thác

Trong trang admin, link xóa user có dạng `/admin/delete?username=carlos`.

Điểm quan trọng: `X-Original-URL` **chỉ ghi đè đường dẫn (path)**, còn query string vẫn được lấy từ request line. Do đó ta đặt tham số ở request line và path ở header:

```http
GET /?username=carlos HTTP/1.1
Host: LAB-ID.web-security-academy.net
X-Original-URL: /admin/delete
```

![Xóa user carlos thành công](images/image2.png)

User `carlos` bị xóa → **lab solved**.

---

## 2. Lab: Method-based access control can be circumvented

### Phân tích

Đăng nhập bằng `administrator:admin` và thực hiện đổi role một user. Request trả về **302**, xác định được endpoint `/admin-roles` xử lý việc đổi role rồi chuyển hướng về trang quản trị sau khi thành công.

![Request đổi role bằng tài khoản admin](images/image3.png)

### Khai thác

Thử đổi HTTP method từ `POST` sang `GET` để kiểm tra xem endpoint có áp dụng cơ chế kiểm soát quyền khác nhau giữa hai phương thức hay không. Thay vì gửi dữ liệu trong request body, ta chuyển các tham số `username` và `action` lên query string, đồng thời dùng session của `wiener`:

```http
GET /admin-roles?username=wiener&action=upgrade HTTP/1.1
Host: LAB-ID.web-security-academy.net
Cookie: session=<SESSION_WIENER>
```

![Gửi request GET bằng session của wiener](images/image4.png)

Quay lại đăng nhập bằng `wiener` → user đã được nâng quyền admin → **lab solved**.

![Lab solved](images/image5.png)

---

## 3. Lab: Multi-step process with no access control on one step

### Phân tích

Đăng nhập bằng `administrator:admin` và thực hiện đổi role một user. Request trả về **302**, xác định endpoint `/admin-roles` xử lý việc đổi role.

![Request đổi role bằng tài khoản admin](images/image6.png)

Khi đổi role, ứng dụng hiển thị thêm một **trang xác nhận**. Bắt request ở bước xác nhận trong Burp Suite ta thấy body:

```
action=upgrade&username=wiener&confirmed=true
```

HTTP là giao thức stateless, không có "trạng thái bắt buộc đi tuần tự" giữa các bước. Nếu server chỉ kiểm tra quyền ở bước đầu mà bỏ qua bước xác nhận, ta có thể gửi thẳng request của bước cuối.

### Khai thác

Đăng nhập `wiener:peter`, lấy session của `wiener` và gửi thẳng request xác nhận:

```http
POST /admin-roles HTTP/1.1
Host: LAB-ID.web-security-academy.net
Cookie: session=<SESSION_WIENER>
Content-Type: application/x-www-form-urlencoded

username=wiener&action=upgrade&confirmed=true
```

![Gửi thẳng bước xác nhận bằng session wiener](images/image7.png)

User `wiener` được nâng quyền admin → **lab solved**.

---

## 4. Lab: Referer-based access control

### Phân tích

Đăng nhập bằng `administrator:admin` và thực hiện đổi role một user. Request trả về **302**, xác định endpoint `/admin-roles` xử lý việc đổi role.

![Request đổi role bằng tài khoản admin](images/image8.png)

Endpoint `/admin-roles` kiểm soát truy cập dựa trên header **`Referer`** thay vì quyền thực sự của user: chỉ cần `Referer` trỏ tới `/admin` là request được chấp nhận. Header `Referer` hoàn toàn do client kiểm soát.

### Khai thác

Đăng nhập `wiener:peter`, gửi request kèm session của `wiener` và header `Referer` giả mạo:

```http
GET /admin-roles?username=wiener&action=upgrade HTTP/1.1
Host: LAB-ID.web-security-academy.net
Cookie: session=<SESSION_WIENER>
Referer: https://LAB-ID.web-security-academy.net/admin
```

![Giả mạo Referer để nâng quyền](images/image9.png)

User `wiener` được nâng quyền admin → **lab solved**.

---

## Tổng kết & cách phòng chống

| Lỗ hổng | Nguyên nhân | Khắc phục |
|---------|-------------|-----------|
| URL-based bypass | Front-end chặn theo URL, back-end lại tin header `X-Original-URL` / `X-Rewrite-URL` | Tắt hỗ trợ các header ghi đè URL hoặc kiểm tra quyền ở back-end theo path thực tế được xử lý |
| Method-based bypass | Chỉ kiểm tra quyền cho `POST`, bỏ sót `GET` | Áp dụng kiểm soát quyền cho mọi HTTP method; chỉ cho phép method cần thiết |
| Multi-step process | Chỉ kiểm tra quyền ở bước đầu, bước xác nhận không kiểm tra | Kiểm tra quyền ở **mọi** bước của quy trình |
| Referer-based | Tin tưởng header `Referer` do client gửi | Không dùng `Referer` (hay bất kỳ dữ liệu client kiểm soát) để quyết định quyền; xác thực dựa trên session/role phía server |

**Nguyên tắc chung:** mọi quyết định phân quyền phải được thực hiện ở phía server, dựa trên danh tính và vai trò của user trong session, áp dụng nhất quán cho mọi endpoint, method và bước xử lý (deny by default).
