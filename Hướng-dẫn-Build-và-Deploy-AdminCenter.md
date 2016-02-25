## Hướng dẫn Build và Deploy AdminCenter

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

user:  thinnv  hoặc tungpt  hoặc hungnv