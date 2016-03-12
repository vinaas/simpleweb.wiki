### Các bước tiến hành

### I. Lấy source code mẫu 

1. Download file từ đường dẫn [tại đây](https://github.com/baotnq/metalsmith-base/archive/master.zip)
2. Giải nén file vừa download, đọc sơ hướng dẫn sử dụng trong file ```README.md```

### Chuyển đổi từ theme có sẵn

Mỗi theme có sẵn thường có 2 phần cơ bản: 

- assests là các files dùng chung (css, js) cho tất cả các trang trong theme
- từng file html cho từng trang cụ thể: ví dụ index.html (trang chủ), blog.html, ....

#### 1. Đối với các file assets

Copy tất cả file assests vào thư mục /sources, kiểm tra sẽ thấy là tất cả các file này sẽ được sinh ra trong thư mục /build. 

#### 2. Đối với các file html
Thử tạo ra file index.html và hiển thị trên browsers

1. Copy  file index.html vào thư mục /layout
2. tạo ra 1 file index.md trong thư mục /content có nội dung cơ bản bên dưới, chú ý các nội dung này nằm giữa 2 dòng ```---``` :

```
---
title: Index        
url: /
description: Index Page
layout: index.html      #lưu ý here
permalink: false
function: home
---
```

- chú ý: layout điều chỉnh để trỏ tới file index.html đã copy vào thư mục /layout trong bước 1
- Kiểm tra trên browser xem file index.html đã hiển thị đúng chưa bằng cách chạy lại lệnh ```__RUN.bat```





