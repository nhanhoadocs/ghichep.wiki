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
- Lệnh liệt kê các images trong RDB

   ```sh
   rbd -p ten_pools ls -l
   ```

  - Ví dụ: `rbd -p volumes ls -l`. Trong đó `volumes` là tên pool RDB đã tạo trước đó.

