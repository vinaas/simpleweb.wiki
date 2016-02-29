### Chú ý:
1. **User:  thinnv  hoặc tungpt  hoặc hungnv [http://git.vinaas.com](http://git.vinaas.com)**

2. **chỉ cần push lên, server sẽ cập nhật version mới. Nếu việc cập nhật không xảy ra, thì báo Bảo biết.**

### Cách triên khai lên admincenter.vinaas.com

1. Sau khi build, và test chạy ổn, thực hiện bước bên dưới:

  ```shell
    gulp export
  ```
 Export sẽ làm tăng tốc độ khi chạy thực tế, do kết hợp các bundle và zip.

 sau khi export nhớ chạy lại code dưới để có thể test local được

 ```shell
   gulp unbundle
 ```

2. Copy code từ 2 folder /dist/* và /jspm_packages/* vào thư mục /export

3. push code mới trong /export vào git   https://git.vinaas.com/admincenter_webapp.git với các

### Cách triên khai lên api-admincenter.vinaas.com

1. Build MVC thành công
2. Public sang thu mục /public
3. push toàn bộ thư mục /public lên http://git.vinaas.com/admincenter_api.git

** Lưu ý là đang build theo dạng Release/ x64, cẩn thận khi build trên máy khác.
Nếu bị lỗi thì roll back và push lên lại**
