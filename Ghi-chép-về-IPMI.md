# Các chú ý về IPMI

## Tham khảo:
- https://mathias-kettner.com/cms_agent_linux.html
- https://alexsguardian.net/2019/02/22/ipmi-monitoring-via-telegraf/

## Lệnh IPMICó 02 tùy chọn lệnh để làm việc với IPMI
### Sử dụng freeipmiipmi-sensors

### Sử dụng ipmitool

#### Cài đặt
- Cài đặt gói IPMI trên các distro

Centos: 
```
yum install OpenIPMI ipmitool -y
```
#### Các lệnh của ipmitool

- Kiểm tra danh sách các sensor
```
ipmitool sensor list
```

- Kiểm tra thông tin IP của IMPI, kết quả trả về là IP Address dùng để điều khiển thông qua IPMI

```
ipmitool lan print 1
```
- Các lệnh kiểm tra vắn tắt thông tin của một số sensor quan trọng
```
ipmitool sdr list
ipmitool sdr type list
ipmitool sdr type Temperature
ipmitool sdr type Fan
ipmitool sdr type 'Power Supply'
```

- Kiểm tra thông tin ipmi từ xa bằng lệnh, lệnh này được thực hiện kiểm tra ipmi của các node ở xa, lưu ý cần cấu hình cho phép thao tác IPMI từ xa trước

```
ipmitool -I lanplus -H dia_chi_IP_IPMI -U root -P mat_khau sdr -v

ipmitool -I lanplus -H 192.168.70.229 -U root -P mat_khau sensor
```