###  [Bonobo Git Server](https://github.com/jakubgarfield/Bonobo-Git-Server) 

Kế thừa để phát triển AdminCP cho thay đổi thông tin cho website sử dụng Docpad

#### Công việc cần thực hiện

* Bổ sung thêm phần Add, Edit files (chủ yếu là .md) cho repository, và cập nhật vào đúng file trong .git
* Mỗi field dữ liệu sử dụng prefix để xác định format (strTitle, intPrice, datePost,....)
* Khi Save/Upate, hệ thống tự động tạo 1 commit 
* Phân quyền theo group users: 2 group chính:  Editor | Developer

#### Hệ thống áp dụng:

[git.vinaas.com](http://git.vinaas.com)

#### Lợi ích
##### Tận dụng được code có sẵn: 

* phân quyền theo users, teams
* dễ dàng customize, add thêm views quan trị cho file
* MVC5, WebAPI Code, dễ dàng tiếp cận
