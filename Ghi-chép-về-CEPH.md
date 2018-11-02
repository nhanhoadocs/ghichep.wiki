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

  - Kết quả:
    ```
    root@ceph1 ~]# ceph osd pool ls
    rbd
    images
    volumes
    ```


