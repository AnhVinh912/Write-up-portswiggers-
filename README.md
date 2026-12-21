# PortSwigger Web Security Academy — Write-ups

Tổng hợp write-up các lab trên [PortSwigger Web Security Academy](https://portswigger.net/web-security), mỗi chủ đề nằm trong một thư mục riêng.

> ⚠️ **Disclaimer:** Toàn bộ nội dung chỉ phục vụ mục đích học tập và nghiên cứu bảo mật trên môi trường lab được cấp phép của PortSwigger. Không sử dụng cho hệ thống khi chưa có sự cho phép.

## 📂 Chủ đề

| Chủ đề | Số lab | Nội dung |
|--------|:------:|----------|
| [💉 SQL Injection](SQL-Injection/) | 13 | UNION attack, Blind SQLi (boolean, error, time-based), error-based, kèm script Python tự động |
| [🧨 Cross-Site Scripting (XSS)](XSS/) | 13 | DOM XSS, AngularJS injection, bypass WAF/filter, JS string & template literal context, XSS → bypass CSRF |
| [🔐 Access Control](Access-Control/) | 4 | Bypass qua `X-Original-URL`, đổi HTTP method, multi-step process, Referer-based |

## 🗂️ Cấu trúc

```
.
├── Access-Control/
│   ├── README.md
│   └── images/
├── SQL-Injection/
│   ├── README.md
│   ├── images/
│   ├── blind-sqli-conditional-responses.py
│   └── blind-sqli-time-delays-info-retrieval.py
└── XSS/
    ├── README.md
    └── images/
```

## 🛠️ Công cụ

- [Burp Suite](https://portswigger.net/burp) (Proxy, Repeater, Intruder)
- Python 3 + `requests`
