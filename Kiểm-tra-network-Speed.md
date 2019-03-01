# Mô hình 
![](http://prntscr.com/mrpvp7) 

<img src="http://prntscr.com/mrpvp7">
---
### Trên Server

IP : 192.168.20.159

OS : Centos 7

- Cài đặt phần mềm kiểm tra : 
```sh
yum install epel-release -y
yum install iperf nload -y
```

- Bật mode iperf server : 
```sh
iperf -s
```

-Tắt firewalld trên Client
```sh
systemctl stop firewalld
```

### Trên Client 

IP : 192.168.20.159

OS : Centos 7

- Cài đặt phần mềm kiểm tra : 
```sh
yum install epel-release -y
yum install iperf nload -y
```

-Tắt firewalld trên Server
```sh
systemctl stop firewalld
```

### Thực hiện kiểm tra
- Trên Client, thực hiện đẩy gói TCP tới server, kiểm tra traffic network trên card 10G của Client. 
- Thực hiện đẩy iperf TCP
```sh
iperf -c 192.168.20.159 -i1 -t 100 -m
```

![1](http://prntscr.com/mrpyxh) 

Bandwidth được đẩy lên ~9,3 Gbits/sec nghĩa là card 10GB đã chuẩn.

- Kiểm tra trên network traffic của cả client và server.

- Trên client, interface sẽ có Outgoing traffic ~9 Gbits/sec

![1](http://prntscr.com/mrq5md) 

- Trên server, interface sẽ có Incoming traffic

![1](http://prntscr.com/mrq6g9) 

Kết quả như trên nghĩa là 2 card 10G trên Client và Server đã OK.