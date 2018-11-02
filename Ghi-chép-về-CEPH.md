Các ghi chép về CEPH, bao gồm:
- Các trick & tip
- Các lệnh hay dùng
- Các lệnh hữu ích

### 

# 1. Lệnh làm việc với CEPH Cơ bản

- Lệnh kiểm tra các pool đang có trong CEPH Cluser

   ```sh
   ceph osd pool ls
   ```
- Lệnh liệt kê các images trong RDB. Kết quả trả về là danh sách các images RDB được tạo trong pool.

   ```sh
   rbd -p <ten_pool> ls -l
   ```
  Trong đó: 
  - `ten_pool`: Đây là tên của pool được tạo trước đó.

- Lệnh xem thông tin của một images trong RDB pool

  ```sh
  rbd -p <ten_pools> info <ID_images>
  ```
  Trong đó:
  - `ten_pool`: là tên của pools chứa RBD images cần xem.
  - `ID_images`: ID của images được show trong một pool trước đó.
