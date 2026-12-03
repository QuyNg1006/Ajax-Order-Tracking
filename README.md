# Live Order Tracking -- Đồ án giữa kỳ Topic 2: AJAX

Ứng dụng theo dõi trạng thái đơn hàng được xây dựng để minh họa và so
sánh ba phương pháp cập nhật dữ liệu:

1.  **Full-Page Reload** -- tải lại toàn bộ trang.
2.  **AJAX Fetch** -- gửi yêu cầu lấy dữ liệu JSON và cập nhật nội dung
    bảng mà không tải lại trang.
3.  **HTTP Long Polling** -- giữ yêu cầu chờ đến khi dữ liệu thay đổi
    hoặc hết thời gian chờ, sau đó tự động cập nhật giao diện.

## 1. Công nghệ sử dụng

  Thành phần            Công nghệ
  --------------------- --------------------------------------------
  Backend               Python, Flask
  Frontend              HTML5, CSS3, Bootstrap 5, JavaScript thuần
  Giao tiếp             HTTP, Fetch API, JSON
  Lưu trữ dữ liệu       Tệp JSON cục bộ
  Kiểm thử              Python test script, Flask test client
  Công cụ thực nghiệm   Chrome DevTools -- Network và quan sát DOM
  Quản lý mã nguồn      Git, GitHub

> **Lưu ý:** Dự án sử dụng `data/orders.json` để lưu dữ liệu mẫu, không
> sử dụng hệ quản trị cơ sở dữ liệu. Không cần cài MySQL, PostgreSQL
> hoặc SQL Server. Ứng dụng demo không yêu cầu đăng nhập.

## 2. Yêu cầu trước khi cài đặt

-   Python **3.9 trở lên**.
-   Git (chỉ cần nếu tải dự án bằng GitHub).
-   Trình duyệt Google Chrome hoặc trình duyệt hiện đại tương đương.
-   Kết nối Internet khi tải thư viện Python lần đầu. Giao diện sử dụng
    Bootstrap CSS từ CDN nên cần Internet để tải đầy đủ kiểu dáng
    Bootstrap.

Kiểm tra Python:

**Windows -- PowerShell**

``` powershell
python --version
```

Nếu lệnh `python` không hoạt động, thử:

``` powershell
py --version
```

**macOS -- Terminal**

``` bash
python3 --version
```

## 3. Tải và mở dự án

### Cách A -- Tải từ GitHub

Mở trang repository của nhóm, chọn **Code → Download ZIP**, sau đó giải
nén tệp ZIP.

Hoặc nếu đã có địa chỉ repository:

``` bash
git clone <REPOSITORY_URL>
cd Ajax-Order-Tracking-main
```

Thay `<REPOSITORY_URL>` bằng địa chỉ GitHub thực tế của nhóm.

### Cách B -- Đã có tệp ZIP

1.  Giải nén `Ajax-Order-Tracking-main.zip`.
2.  Mở thư mục `Ajax-Order-Tracking-main` bằng VS Code.
3.  Mở Terminal tích hợp trong VS Code.
4.  Kiểm tra Terminal đang đứng tại thư mục gốc, nơi có file `app.py`.

Cấu trúc thư mục chính:

``` text
Ajax-Order-Tracking-main/
│
├── app.py
├── requirements.txt
├── test_day02.py
├── README.md
├── .gitignore
│
├── data/
│   └── orders.json
│
├── docs/
│   └── API_SPEC.md
│
├── templates/
│   └── index.html
│
└── static/
    ├── css/
    │   └── style.css
    │
    └── js/
        ├── app.js
        └── long-polling.js
```

**Chức năng các tệp và thư mục:**

  -----------------------------------------------------------------------
  Tệp/thư mục                         Chức năng
  ----------------------------------- -----------------------------------
  `app.py`                            Ứng dụng Flask; xử lý trang chủ,
                                      API lấy đơn hàng, API cập nhật và
                                      API Long Polling.

  `requirements.txt`                  Khai báo thư viện Python cần cài
                                      đặt.

  `data/orders.json`                  Lưu 12 đơn hàng mẫu dưới dạng JSON.

  `templates/index.html`              Giao diện HTML được Flask hiển thị.

  `static/css/style.css`              Định dạng giao diện.

  `static/js/app.js`                  Xử lý lựa chọn phương pháp cập
                                      nhật, AJAX Fetch và cập nhật DOM.

  `static/js/long-polling.js`         Quản lý phiên Long Polling ở phía
                                      trình duyệt.

  `test_day02.py`                     Kiểm thử tự động các API, cập nhật
                                      dữ liệu, đồng bộ Long Polling và
                                      timeout.

  `docs/API_SPEC.md`                  Tài liệu mô tả hợp đồng API giữa
                                      Frontend và Backend.
  -----------------------------------------------------------------------

## 4. Cài đặt và chạy trên Windows

Các lệnh dưới đây sử dụng **PowerShell**. Trước tiên, mở Terminal tại
thư mục gốc của dự án.

### Bước 1 -- Tạo môi trường Python riêng

``` powershell
python -m venv .venv
```

### Bước 2 -- Kích hoạt môi trường

``` powershell
.\.venv\Scripts\Activate.ps1
```

Nếu PowerShell chặn việc chạy script kích hoạt môi trường, thực hiện
lệnh sau trong cửa sổ PowerShell hiện tại:

``` powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Sau đó kích hoạt lại:

``` powershell
.\.venv\Scripts\Activate.ps1
```

Khi kích hoạt thành công, đầu dòng Terminal thường xuất hiện `(.venv)`.

### Bước 3 -- Cập nhật pip và cài thư viện

``` powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Tệp `requirements.txt` hiện khai báo Flask phiên bản từ 3.1 đến dưới
4.0.

### Bước 4 -- Khởi chạy ứng dụng

``` powershell
python app.py
```

Khi chạy thành công, Flask hiển thị địa chỉ máy chủ tương tự:

``` text
 * Serving Flask app 'app'
 * Running on http://127.0.0.1:5000
```

### Bước 5 -- Mở ứng dụng

Mở Google Chrome và truy cập:

**http://127.0.0.1:5000**

Không cần tài khoản hoặc mật khẩu.

### Bước 6 -- Dừng ứng dụng

Quay lại Terminal đang chạy Flask và nhấn:

``` text
Ctrl + C
```

## 5. Cài đặt và chạy trên macOS

Mở Terminal tại thư mục gốc `Ajax-Order-Tracking-main`.

### Bước 1 -- Kiểm tra Python

``` bash
python3 --version
```

### Bước 2 -- Tạo môi trường Python riêng

``` bash
python3 -m venv .venv
```

### Bước 3 -- Kích hoạt môi trường

``` bash
source .venv/bin/activate
```

Khi kích hoạt thành công, đầu dòng Terminal thường xuất hiện `(.venv)`.

### Bước 4 -- Cập nhật pip và cài thư viện

``` bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### Bước 5 -- Khởi chạy ứng dụng

``` bash
python app.py
```

### Bước 6 -- Mở ứng dụng

Mở Safari hoặc Google Chrome và truy cập:

**http://127.0.0.1:5000**

### Bước 7 -- Dừng ứng dụng

Nhấn `Ctrl + C` trong Terminal đang chạy Flask.

## 6. Kiểm thử tự động

Dự án có sẵn tệp `test_day02.py`. Tệp này sử dụng Flask test client và
dữ liệu tạm để kiểm tra chức năng mà không ghi thay đổi vào
`data/orders.json` thực tế.

Mở **Terminal thứ hai** tại thư mục gốc của dự án. Nếu sử dụng môi
trường ảo, kích hoạt môi trường đó trước.

**Windows -- PowerShell**

``` powershell
.\.venv\Scripts\Activate.ps1
python test_day02.py
```

**macOS**

``` bash
source .venv/bin/activate
python test_day02.py
```

Các nhóm kiểm thử bao gồm:

-   Truy cập trang chủ và lấy danh sách đơn hàng.
-   Kiểm tra JSON, trạng thái không hợp lệ và mã đơn hàng không tồn tại.
-   Kiểm tra tham số phiên bản Long Polling không hợp lệ.
-   Kiểm tra dữ liệu ban đầu và phiên bản dữ liệu.
-   Kiểm tra trường hợp trạng thái không thay đổi.
-   Kiểm tra API PUT và khả năng lưu dữ liệu.
-   Kiểm tra request Long Polling đang chờ được đánh thức khi có cập
    nhật.
-   Kiểm tra timeout khoảng 20 giây.

Kết quả thành công kết thúc bằng thông báo:

``` text
All checks passed; actual orders.json unchanged.
```

> Bài kiểm thử timeout cần khoảng 20 giây. Đây là thời gian chờ được
> thiết kế trong bài kiểm thử, không phải lỗi treo chương trình. Không
> cần cài `pytest` để chạy tệp này.

## 7. Các API được triển khai

Địa chỉ gốc khi chạy local:

``` text
http://127.0.0.1:5000
```

  ------------------------------------------------------------------------------------
  Phương thức             Đường dẫn                            Chức năng
  ----------------------- ------------------------------------ -----------------------
  `GET`                   `/`                                  Hiển thị bảng theo dõi
                                                               đơn hàng bằng HTML.

  `GET`                   `/api/orders`                        Trả về danh sách đơn
                                                               hàng dưới dạng JSON.

  `PUT`                   `/api/orders/<id>`                   Cập nhật trạng thái của
                                                               một đơn hàng.

  `GET`                   `/api/orders/poll?since=<version>`   Chờ phiên bản dữ liệu
                                                               thay đổi hoặc hết thời
                                                               gian chờ.
  ------------------------------------------------------------------------------------

### 7.1. Lấy danh sách đơn hàng

Mở trình duyệt tại:

``` text
http://127.0.0.1:5000/api/orders
```

Hoặc dùng lệnh:

**Windows -- PowerShell**

``` powershell
Invoke-RestMethod "http://127.0.0.1:5000/api/orders"
```

**macOS**

``` bash
curl http://127.0.0.1:5000/api/orders
```

### 7.2. Cập nhật trạng thái đơn hàng

Ví dụ cập nhật đơn hàng số 1 sang trạng thái `Shipping`.

**Windows -- PowerShell**

``` powershell
Invoke-RestMethod `
  -Uri "http://127.0.0.1:5000/api/orders/1" `
  -Method Put `
  -ContentType "application/json" `
  -Body '{"status":"Shipping"}'
```

**macOS**

``` bash
curl -X PUT http://127.0.0.1:5000/api/orders/1 \
  -H "Content-Type: application/json" \
  -d '{"status":"Shipping"}'
```

Các trạng thái hợp lệ:

-   `Pending`
-   `Processing`
-   `Shipping`
-   `Delivered`

Khi trạng thái thực sự thay đổi, Backend cập nhật `updated_at`, lưu lại
`orders.json`, tăng phiên bản dữ liệu và thông báo cho các request Long
Polling đang chờ.

Nếu gửi lại đúng trạng thái hiện tại, Backend không tăng phiên bản dữ
liệu.

### 7.3. Kiểm tra Long Polling

Mở địa chỉ:

``` text
http://127.0.0.1:5000/api/orders/poll?since=0
```

Hoặc dùng:

``` bash
curl "http://127.0.0.1:5000/api/orders/poll?since=0"
```

Tham số `since` là phiên bản dữ liệu client đang biết, không phải thời
gian.

-   Nếu phiên bản server khác `since`, Backend trả về dữ liệu mới.
-   Nếu chưa có thay đổi, request chờ tối đa 20 giây.
-   Khi hết thời gian chờ, Backend trả về `changed: false` và
    `orders: []`.
-   Nếu `since` không phải số nguyên không âm, Backend trả về HTTP 400.

## 8. Hướng dẫn thực hiện demo

1.  Chạy Flask bằng `python app.py`.
2.  Mở `http://127.0.0.1:5000`.
3.  Chọn **Full-Page Reload**, sau đó bấm **Refresh Orders** để minh họa
    tải lại toàn bộ trang.
4.  Chọn **AJAX Fetch**, bấm **Refresh Orders** và quan sát request
    trong Chrome DevTools → Network → Fetch/XHR.
5.  Chọn **Long Polling**, quan sát request đang chờ trong Network.
6.  Mở Terminal thứ hai và gửi API PUT để đổi trạng thái một đơn hàng.
7.  Quan sát giao diện tự động cập nhật mà không cần tải lại trang.
8.  Quan sát response trong Network để kiểm tra `changed`, `version` và
    `orders`.
9.  Có thể chờ khoảng 20 giây khi không có cập nhật để quan sát trường
    hợp timeout.

Ví dụ lệnh cập nhật dùng trong demo:

``` powershell
Invoke-RestMethod -Uri "http://127.0.0.1:5000/api/orders/1" -Method Put -ContentType "application/json" -Body '{"status":"Shipping"}'
```

Nếu trạng thái đơn hàng số 1 đã là `Shipping`, hãy chọn một trạng thái
khác để tạo thay đổi mới.

## 9. Dữ liệu và lưu ý khi demo

-   Dữ liệu ban đầu gồm 12 đơn hàng mẫu, sử dụng tên và thông tin giả
    lập.
-   Dữ liệu được lưu tại `data/orders.json`.
-   Các lần cập nhật qua API PUT được lưu vào tệp JSON thật và có thể
    vẫn còn sau khi tắt rồi chạy lại ứng dụng.
-   Nên sao lưu `data/orders.json` trước khi thực hiện demo hoặc thử
    nghiệm cập nhật dữ liệu.
-   Nếu muốn khôi phục dữ liệu ban đầu và dự án đang được quản lý bằng
    Git, có thể dùng `git restore data/orders.json`. **Lệnh này sẽ bỏ
    mọi thay đổi chưa lưu trên Git đối với tệp đó**, vì vậy hãy sao lưu
    trước.
-   Bootstrap CSS được tải từ CDN. Nếu không có Internet, giao diện có
    thể thiếu một phần định dạng, nhưng các chức năng Flask/API vẫn có
    thể chạy nếu thư viện đã được cài đặt.

## 10. Xử lý lỗi thường gặp

### Lỗi: `python` không được nhận diện trên Windows

Kiểm tra:

``` powershell
py --version
```

Nếu lệnh này hoạt động, có thể dùng `py` thay cho `python`, ví dụ:

``` powershell
py -m venv .venv
```

### Lỗi: `ModuleNotFoundError: No module named 'flask'`

Kích hoạt môi trường ảo rồi cài lại thư viện:

``` bash
python -m pip install -r requirements.txt
```

### Lỗi: `can't open file '...app.py'`

Terminal đang đứng sai thư mục. Di chuyển vào thư mục
`Ajax-Order-Tracking-main`, nơi chứa `app.py`, rồi chạy lại:

``` bash
python app.py
```

Kiểm tra thư mục hiện tại bằng:

**Windows**

``` powershell
dir
```

**macOS**

``` bash
pwd
ls
```

### Lỗi: `Address already in use` hoặc không thể dùng cổng 5000

Có thể một tiến trình khác đang sử dụng cổng 5000. Dừng ứng dụng Flask
cũ bằng `Ctrl + C`, sau đó chạy lại dự án.

### Trang web không hiển thị đầy đủ kiểu dáng

Kiểm tra kết nối Internet vì Bootstrap CSS được tải từ CDN trong
`templates/index.html`.

## 11. Giới hạn của phiên bản demo

-   Đây là ứng dụng học thuật chạy trên máy local.
-   Dữ liệu được lưu trong một tệp JSON, không phải cơ sở dữ liệu quan
    hệ.
-   Ứng dụng không có chức năng đăng nhập hoặc phân quyền.
-   Cơ chế Long Polling sử dụng biến phiên bản trong bộ nhớ của một tiến
    trình Flask.
-   Máy chủ phát triển tích hợp của Flask được dùng cho mục đích thực
    nghiệm, không phải cấu hình triển khai production.

## 12. Tóm tắt lệnh chạy nhanh

**Windows -- PowerShell**

``` powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python app.py
```

**macOS -- Terminal**

``` bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

Mở trình duyệt:

``` text
http://127.0.0.1:5000
```

Chạy kiểm thử trong Terminal thứ hai:

``` bash
python test_day02.py
```

------------------------------------------------------------------------

**Đồ án giữa kỳ -- Web Programming & Applications (503073)**\
**Topic 2 -- AJAX: Live Order Tracking**
