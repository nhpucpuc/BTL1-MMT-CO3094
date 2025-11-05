## Run app2.local backend:
python start_backend.py --server-ip 127.0.0.1 --server-port 9001
python start_backend.py --server-ip 127.0.0.1 --server-port 9002

## Run proxy
python start_proxy.py

## Run app
python start_sampleapp.py

## curl
curl -v http://app2.local:8080/login

Browser
  ↓
Proxy (port 8080)
  ↓
Backend (port 9001)
  ↓
HttpAdapter (handle_client)
  ↓
Request.prepare() → parse header, body, cookies
  ↓
req.hook = routes.get((method, path))
  ↓
hook(req)  → gọi hàm login_api(), index(), v.v.
  ↓
Response.build_response(req)
  ↓
Proxy ← gửi trả browser


(Client Browser /  curl -v http://app2.local:8080/)
          │
          ▼
   ┌───────────────────┐
   │     Proxy.py      │  port 8080
   │───────────────────│
   │ run_proxy()       │ → accept()
   │ └─ handle_client()│ → đọc Host header
   │    └─ resolve_routing_policy()
   │        chọn backend (round-robin)
   │    └─ forward_request() 
   │        ├─ connect() tới backend (9001/9002)
   │        ├─ gửi request
   │        └─ recv() response (timeout 2s)
   └───────────────────┘
          │
          ▼
   ┌───────────────────┐
   │    Backend.py     │ port 9001 / 9002
   │───────────────────│
   │ run_backend()     │ → accept()
   │ └─ handle_client()│ → gọi HttpAdapter
   │    └─ handle_client() đọc request
   │         build Response (Connection: close)
   │         sendall(response)
   └───────────────────┘


# Lý Thuyết Cơ Bản của Project

Mô hình **Lập trình Socket (Socket Programming)** để thiết lập giao tiếp mạng giữa máy khách (Client) và máy chủ (Server).


VD xem clip YouTube này cho dễ hiểu: https://youtu.be/3QiPPX-KeSc?si=h7wkdPrlLBJRr4-R

---

## 1. Socket

Sử dụng **module `socket`** của Python để xây dựng kết nối mạng.

| Thuật Ngữ | Kiểu Dữ Liệu | Mô Tả |
| :--- | :--- | :--- |
| **`ip` (Địa chỉ IP)** | `str` | **Địa chỉ Giao thức Internet.** Đây là địa chỉ định danh duy nhất của thiết bị trong một mạng. |
| | | VD: Địa chỉ `192.168.1.x` là **Địa chỉ IP Riêng (Private IP)**, dùng trong mạng nội bộ (LAN). Để xác định,  mở **Command Prompt (CMD)** và nhập lệnh **`ipconfig`** (trên Windows) hoặc **`ifconfig`/`ip a`** (trên Linux/macOS) và tìm dòng **`IPv4 Address`**. |
| **`port` (Cổng)** | `int` | **Số cổng logic** được sử dụng để xác định **ứng dụng/dịch vụ** cụ thể trên Server mà request của Client muốn kết nối đến. |
| | | Các số cổng phổ biến thường dùng trong phát triển: `5050`, `5000`, `8080`, `3000`, `80` (HTTP), `443` (HTTPS), v.v. |
| **`ADDR` - Trong Project đặt là `connaddr` (Địa chỉ Kết nối)** | `tuple` | Là một **tuple** chứa thông tin địa chỉ đầy đủ để kết nối: **`(ip, port)`**. |
| | | Được sử dụng để ràng buộc (bind) Server hoặc kết nối (connect) Client. |
| **`conn` (Kết nối Socket)** | `socket object` | Đây là **đối tượng socket mới** được tạo ra sau khi Server chấp nhận (accept) một kết nối đến từ Client. |
| | | Đối tượng này chứa **tất cả thông tin và dữ liệu** của kết nối đang hoạt động (active connection) giữa Client và Server (kênh giao tiếp). Server sử dụng `conn` để gửi và nhận dữ liệu tới Client đó. |


# 2. Các Module và TODO

*Sắp xếp theo thứ tự TODO cần làm trong BTL.*

## 2.1. `daemon/request.py` (Đối Tượng Request Parser)

File này định nghĩa class **`Request`**, là đối tượng lưu trữ và quản lý tất cả các thành phần đã được phân tích của một yêu cầu HTTP đến (incoming request).

### 2.1.1 Quy Trình Phân Tích (`prepare`):

Hàm `prepare(request, routes)` là hàm chính để xử lý request thô:

1.  **Trích xuất Request Line:** Dùng `extract_request_line` để lấy **`method`** (GET, POST), **`path`** (đường dẫn), và **`version`** (HTTP/1.1).
2.  **Trích xuất Headers:** Dùng `prepare_headers` để phân tích các dòng Header thành dictionary `self.headers`.
3.  **Định tuyến Hook:** So khớp `(method, path)` với `routes` để tìm hàm xử lý (hook) tương ứng.

### 2.1.2 TODO:

* **Xử lý Cookies (trong `prepare`)**:
    * **Cần triển khai** logic để phân tích chuỗi Cookies thô (`key=value;...`) từ header thành một cấu trúc dữ liệu dễ dùng (ví dụ: dictionary) và gán cho thuộc tính `self.cookies`.
* **Xử lý Content-Length (trong `prepare_content_length`)**:
    * **Cần triển khai** việc tính toán chính xác kích thước byte của body Request và cập nhật Header `Content-Length` thay vì cố định giá trị "0".
* **Xử lý Xác thực (trong `prepare_body` và `prepare_auth`)**:
    * **Cần triển khai** cơ chế để phân tích và thiết lập đối tượng xác thực (`self.auth`) nếu thông tin xác thực (như token, username/password) được cung cấp trong Request.

## 2.2 `daemon/response.py` (Đối Tượng Response Builder)

Class `Response` xây dựng và trả về phản hồi HTTP hoàn chỉnh (Status Line, Headers, và Content).

| Vị trí | Nhiệm Vụ Cần Phát Triển (TODO) | Mục Đích |
| :--- | :--- | :--- |
| `prepare_content_type` | **Mở rộng hỗ trợ MIME Type.** | Cần thêm logic để xử lý các loại tệp tin khác (như `video/mp4`, `text/xml`, `application/zip`) và xác định thư mục cơ sở (`base_dir`) tương ứng. |
| `build_content` | **Tải nội dung tệp tin.** | Cần triển khai logic để **mở và đọc nội dung tệp tin** (ở chế độ nhị phân `rb`) từ đường dẫn đã xác định. |
| `build_response_header` | **Định dạng Headers (Header Formatting).** | Cần triển khai bước để **chuyển đổi dictionary Headers** thành chuỗi định dạng chuẩn của HTTP (`Key: Value\r\n`). |
| `build_response_header` | **Xử lý Xác thực (lặp lại).** | Đảm bảo rằng cơ chế xác thực (ví dụ: tạo header `WWW-Authenticate`) được xử lý nếu cần thiết khi xây dựng Response Header. |
| `build_response` | **Thêm logic hỗ trợ các đối tượng.** | Cần bổ sung logic để gọi các hàm xử lý nội dung cho các loại tệp tin khác đã được hỗ trợ (sau khi hoàn thành TODO `prepare_content_type`). |


## 2.3. Về File `httpadapter.py` (Bộ Điều Hợp HTTP)

File này định nghĩa class `HttpAdapter`, dùng để quản lý các kết nối của Client và điều hướng (routing) request của họ đi vào các routes phù hợp theo yêu cầu.

### 2.3.1 Các Thành Phần Chính:

* **`__init__`**: Khởi tạo các thuộc tính cần thiết cho một connection của Client: `ip`, `port`, `conn`, `connaddr`, `routes`, `request`, `response`.
    * **`request`**: Là một `Request` object để xử lý dữ liệu được truyền đến từ Client (parsing request headers, body, URL).
    * **`response`**: Là một `Response` object được xây dựng và truyền lại câu trả lời theo yêu cầu.

### 2.3.2 Quy Trình Xử Lý Kết Nối (`handle_client`):

Hàm này xử lý khi có một kết nối của Client đến Server:

1.  **Nhận Dữ liệu:** Nhận tối đa 1024 bytes và giải mã:
    ```python
    msg = conn.recv(1024).decode()
    ```
    (Lưu ý: Việc giới hạn 1024 bytes có thể gây lỗi nếu request quá dài. Trong thực tế cần xử lý header `Content-Length` trước. Nhưng BTL source code ra sao mình sẽ giữ như vậy)

2.  **Xử lý Request Hook & Ứng dụng:**
    * Nếu có Request Hook (hàm được gán cho route), nó sẽ được gọi.
    * **[TODO Cần triển khai]**: Sau đó, cần thực hiện **logic gọi hàm xử lý chính** của route (App handler) để tạo ra nội dung phản hồi.

3.  **Gửi Phản Hồi:**
    * Build response (`resp.build_response(req)`).
    * Gửi toàn bộ response về lại Client (`conn.sendall(response)`).
    * Đóng kết nối (`conn.close()`).

### 2.3.3 Các Chức Năng Khác:

* **`extract_cookies`**: Trích xuất các cặp key-value của Cookie từ Header của Request.
* **`build_proxy_headers`**: Xây dựng các headers cần thiết khi sử dụng Proxy.
    * **[TODO Cần triển khai]**: **Cần thêm logic trích xuất thông tin username/password thực tế** để xây dựng header `Proxy-Authorization`, thay vì dùng dữ liệu giả lập.

---
## 2.4 Về File `daemon/backend.py` (Module Backend Server)

File này chứa logic cốt lõi để khởi động và vận hành máy chủ, sử dụng Socket để giao tiếp mạng và Threading để xử lý đa nhiệm (concurrently).

### 2.4.1 Các Hàm Chính:

* **`create_backend`**: Điểm khởi đầu (Entry Point) để thiết lập và gọi hàm `run_backend`.
* **`run_backend`**:
    * Khởi tạo **Socket** (`socket.socket(socket.AF_INET, socket.SOCK_STREAM)`).
    * **Ràng buộc** (Bind) IP và Port.
    * **Lắng nghe** (Listen) kết nối đến.
    * Chứa **vòng lặp chính** để liên tục chấp nhận kết nối mới (`server.accept()`).
    * **[TODO Cần triển khai]**: Sau khi chấp nhận một kết nối mới (`conn`, `addr`), máy chủ phải **tạo một luồng (`threading.Thread`) mới** và gán hàm `handle_client` để xử lý kết nối đó, cho phép Server xử lý nhiều Client đồng thời.
* **`handle_client`**:
    * Khởi tạo đối tượng `HttpAdapter` (Class này đã hoàn thành ở phần 2).
    * Ủy thác (delegate) toàn bộ quá trình xử lý HTTP (nhận request, routing, gửi response) cho `HttpAdapter.handle_client`.

### 2.4.2 Tương Tác với `HttpAdapter`:

Module này chỉ tập trung vào việc **quản lý kết nối mạng và đa luồng**. Việc xử lý Request HTTP thực tế **được ủy thác hoàn toàn** cho class `HttpAdapter`.

## 2.5 Về File `start_proxy.py`

File này đóng vai trò là chương trình chính khởi động máy chủ Reverse Proxy. Nó thực hiện việc đọc cấu hình từ file, phân tích các luật chuyển tiếp, và truyền thông tin đó để khởi tạo server.

### 2.5.1 Chức Năng Chính (`parse_virtual_hosts`):

Hàm này đọc file `config/proxy.conf` để phân tích các khối `host` và trích xuất thông tin định tuyến:

1.  **Trích xuất Host:** Tìm tên máy chủ ảo (virtual host).
2.  **Trích xuất `proxy_pass`:** Tìm tất cả các địa chỉ máy chủ backend để chuyển tiếp yêu cầu đến.
3.  **Trích xuất `dist_policy`:** Tìm chính sách phân phối tải (`round-robin` là mặc định).

### 2.5.2 TODO:

* **[TODO Cần triển khai]**: Khi có **nhiều hơn một** địa chỉ `proxy_pass` cho một Host cụ thể, đó là trường hợp **Cân bằng tải (Load Balancing)**.
    * Cần viết logic để **áp dụng chính sách phân phối tải** (`dist_policy`) đã được khai báo (BTL mình dùng Round-Robin) để xác định máy chủ backend sẽ được chọn cho request đó.
    * Việc này sẽ đảm bảo tính ổn định và hiệu suất khi có nhiều máy chủ backend được cấu hình.

### 2.5.3 Khởi Chạy Server:

* Chương trình sử dụng thư viện `argparse` để đọc IP và Port từ dòng lệnh (mặc định là `0.0.0.0:8080`).
* Sau khi phân tích cấu hình, nó gọi hàm `create_proxy(ip, port, routes)` (từ module `daemon`) để khởi động máy chủ Reverse Proxy.#   B T L 1 - M M T - C O 3 0 9 4  
 