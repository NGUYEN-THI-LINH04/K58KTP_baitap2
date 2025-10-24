# K58KTP_baitap2
# Bài tập 02: Lập trình web.
1. Sử dụng github để ghi lại quá trình làm, tạo repo mới, để truy cập public, edit file `readme.md`:
   chụp ảnh màn hình (CTRL+Prtsc) lúc đang làm, paste vào file `readme.md`, thêm mô tả cho ảnh.
2. NỘI DUNG BÀI TẬP:
2.1. Cài đặt Apache web server:
- Vô hiệu hoá IIS: nếu iis đang chạy thì mở cmd quyền admin để chạy lệnh: iisreset /stop
- Download apache server, giải nén ra ổ D, cấu hình các file:
  + D:\Apache24\conf\httpd.conf
  + D:Apache24\conf\extra\httpd-vhosts.conf
  để tạo website với domain: fullname.com
  code web sẽ đặt tại thư mục: `D:\Apache24\fullname` (fullname ko dấu, liền nhau)
- sử dụng file `c:\WINDOWS\SYSTEM32\Drivers\etc\hosts` để fake ip 127.0.0.1 cho domain này
  ví dụ sv tên là: `Đỗ Duy Cốp` thì tạo website với domain là fullname ko dấu, liền nhau: `doduycop.com`
- thao tác dòng lệnh trên file `D:\Apache24\bin\httpd.exe` với các tham số `-k install` và `-k start` để cài đặt và khởi động web server apache.
2.2. Cài đặt nodejs và nodered => Dùng làm backend:
- Cài đặt nodejs:
  + download file `https://nodejs.org/dist/v20.19.5/node-v20.19.5-x64.msi`  (đây ko phải bản mới nhất, nhưng ổn định)
  + cài đặt vào thư mục `D:\nodejs`
- Cài đặt nodered:
  + chạy cmd, vào thư mục `D:\nodejs`, chạy lệnh `npm install -g --unsafe-perm node-red --prefix "D:\nodejs\nodered"`
  + download file: https://nssm.cc/release/nssm-2.24.zip
    giải nén được file nssm.exe
    copy nssm.exe vào thư mục `D:\nodejs\nodered\`
  + tạo file "D:\nodejs\nodered\run-nodered.cmd" với nội dung (5 dòng sau):
@echo off
REM fix path
set PATH=D:\nodejs;%PATH%
REM Run Node-RED
node "D:\nodejs\nodered\node_modules\node-red\red.js" -u "D:\nodejs\nodered\work" %*
  + mở cmd, chuyển đến thư mục: `D:\nodejs\nodered`
  + cài đặt service `a1-nodered` bằng lệnh: nssm.exe install a1-nodered "D:\nodejs\nodered\run-nodered.cmd"
  + chạy service `a1-nodered` bằng lệnh: `nssm start a1-nodered`
2.3. Tạo csdl tuỳ ý trên mssql (sql server 2022), nhớ các thông số kết nối: ip, port, username, password, db_name, table_name
2.4. Cài đặt thư viện trên nodered:
- truy cập giao diện nodered bằng url: http://localhost:1880
- cài đặt các thư viện: node-red-contrib-mssql-plus, node-red-node-mysql, node-red-contrib-telegrambot, node-red-contrib-moment, node-red-contrib-influxdb, node-red-contrib-duckdns, node-red-contrib-cron-plus
- Sửa file `D:\nodejs\nodered\work\settings.js` : 
  tìm đến chỗ adminAuth, bỏ comment # ở đầu dòng (8 dòng), thay chuỗi mã hoá mật khẩu bằng chuỗi mới
    adminAuth: {
        type: "credentials",
        users: [{
            username: "admin",
            password: "chuỗi_mã_hoá_mật_khẩu",
            permissions: "*"
        }]
    },   
   với mã hoá mật khẩu có thể thiết lập bằng tool: https://tms.tnut.edu.vn/pw.php
- chạy lại nodered bằng cách: mở cmd, vào thư mục `D:\nodejs\nodered` và chạy lệnh `nssm restart a1-nodered`
  khi đó nodered sẽ yêu cầu nhập mật khẩu mới vào được giao diện cho admin tại: http://localhost:1880
2.5. tạo api back-end bằng nodered:
- tại flow1 trên nodered, sử dụng node `http in` và `http response` để tạo api
- thêm node `MSSQL` để truy vấn tới cơ sở dữ liệu
- logic flow sẽ gồm 4 node theo thứ tự sau (thứ tự nối dây): 
  1. http in  : dùng GET cho đơn giản, URL đặt tuỳ ý, ví dụ: /timkiem
  2. function : để tiền xử lý dữ liệu gửi đến
  3. MSSQL: để truy vấn dữ liệu tới CSDL, nhận tham số từ node tiền xử lý
  4. http response: để phản hồi dữ liệu về client: Status Code=200, Header add : Content-Type = application/json
  có thể thêm node `debug` để quan sát giá trị trung gian.
- test api thông qua trình duyệt, ví dụ: http://localhost:1880/timkiem?q=thị
2.6. Tạo giao diện front-end:
- html form gồm các file : index.html, fullname.js, fullname.css
  cả 3 file này đặt trong thư mục: `D:\Apache24\fullname`
  nhớ thay fullname là tên của bạn, viết liền, ko dấu, chữ thường, vd tên là Đỗ Duy Cốp thì fullname là `doduycop`
  khi đó 3 file sẽ là: index.html, doduycop.js và doduycop.css
- index.html và fullname.css: trang trí tuỳ ý, có dấu ấn cá nhân, có form nhập được thông tin.
- fullname.js: lấy dữ liệu trên form, gửi đến api nodered đã làm ở bước 2.5, nhận về json, dùng json trả về để tạo giao diện phù hợp với kết quả truy vấn của bạn.
2.7. Nhận xét bài làm của mình:
- đã hiểu quá trình cài đặt các phần mềm và các thư viện như nào?
- đã hiểu cách sử dụng nodered để tạo api back-end như nào?
- đã hiểu cách frond-end tương tác với back-end ra sao?

### 2. NỘI DUNG BÀI TẬP:
### 2.1. Cài đặt Apache web server:
- Vô hiệu hoá IIS: nếu iis đang chạy thì mở cmd quyền admin để chạy lệnh: iisreset /stop
- Download apache server, giải nén ra ổ D, cấu hình các file:
  + D:\Apache24\conf\httpd.conf
  + D:Apache24\conf\extra\httpd-vhosts.conf
  để tạo website với domain: fullname.com
  code web sẽ đặt tại thư mục: `D:\Apache24\fullname` (fullname ko dấu, liền nhau)
- sử dụng file `c:\WINDOWS\SYSTEM32\Drivers\etc\hosts` để fake ip 127.0.0.1 cho domain này
  ví dụ sv tên là: `Đỗ Duy Cốp` thì tạo website với domain là fullname ko dấu, liền nhau: `doduycop.com`
- thao tác dòng lệnh trên file `D:\Apache24\bin\httpd.exe` với các tham số `-k install` và `-k start` để cài đặt và khởi động web server apache.
- Đâu tiên là lên gg viết apache ra chọn cái có link như ảnh để tải

<img width="1808" height="834" alt="Screenshot 2025-10-21 224332" src="https://github.com/user-attachments/assets/c2e51801-cccb-4c04-b554-36d23b00b5b1" />

- Tiếp theo là chọn dowload và chọn vào chữ a number of third party vendors
- 
<img width="1815" height="845" alt="Screenshot 2025-10-21 224357" src="https://github.com/user-attachments/assets/b5d9387a-3248-4b4c-bd25-1a70ac7177c5" />

- Sau đó chọn Apache Louge
  
<img width="1809" height="833" alt="Screenshot 2025-10-21 224427" src="https://github.com/user-attachments/assets/84084c68-5fb3-42fc-8055-33f42560fbcd" />

- chọn win 64

<img width="1808" height="841" alt="Screenshot 2025-10-21 224444" src="https://github.com/user-attachments/assets/47de615a-91fb-4b49-a543-3831d09fac4f" />

+ Cấu hình  D:\Apache24\conf\httpd.conf

<img width="889" height="785" alt="Screenshot 2025-10-22 212321" src="https://github.com/user-attachments/assets/3d069ddc-ae79-4c6a-8f6d-6430a61c9906" />
<img width="876" height="775" alt="Screenshot 2025-10-22 212351" src="https://github.com/user-attachments/assets/43f0bd9f-46f3-4457-bca8-a246f59af424" />
<img width="786" height="410" alt="Screenshot 2025-10-22 213607" src="https://github.com/user-attachments/assets/692ecd58-7abe-41ce-9414-e088533db17c" />

- Cấu hình D:Apache24\conf\extra\httpd-vhosts.conf
<img width="896" height="762" alt="Screenshot 2025-10-22 214911" src="https://github.com/user-attachments/assets/f927e283-51f6-4d05-abb3-6823bc1daf06" />

+ Code web sẽ đặt tại thư mục: `D:\Apache24\fullname` (fullname ko dấu, liền nhau)

<img width="885" height="874" alt="Screenshot 2025-10-22 212555" src="https://github.com/user-attachments/assets/8f99cd39-6c8b-4893-9843-7ad9d66820c6" />
<img width="897" height="863" alt="Screenshot 2025-10-22 212836" src="https://github.com/user-attachments/assets/38101007-964f-4969-8275-00267fb8ba66" />
<img width="743" height="332" alt="Screenshot 2025-10-22 212923" src="https://github.com/user-attachments/assets/5e6c7630-dbdb-478c-815e-b9d31d9f8d3d" />

- sử dụng file `c:\WINDOWS\SYSTEM32\Drivers\etc\hosts` để fake ip 127.0.0.1 cho domain này
  ví dụ sv tên là: `Đỗ Duy Cốp` thì tạo website với domain là fullname ko dấu, liền nhau: `doduycop.com
  
<img width="1073" height="570" alt="Screenshot 2025-10-22 215033" src="https://github.com/user-attachments/assets/e05e26a3-5e69-4fea-968d-85dd1525034a" />

- thao tác dòng lệnh trên file `D:\Apache24\bin\httpd.exe` với các tham số `-k install` và `-k start` để cài đặt và khởi động web server apache.
+ k install
+ 
<img width="953" height="135" alt="image" src="https://github.com/user-attachments/assets/d21c94d5-c14b-4011-9c66-abf5c0959393" />

### Kết quả

<img width="1920" height="1080" alt="Screenshot 2025-10-22 232340" src="https://github.com/user-attachments/assets/a081b574-4448-4f8c-ac4f-05c58bda422b" />

### 2.2. Cài đặt nodejs và nodered => Dùng làm backend:
- Cài đặt nodejs:
  + download file `https://nodejs.org/dist/v20.19.5/node-v20.19.5-x64.msi`  (đây ko phải bản mới nhất, nhưng ổn định)
  + cài đặt vào thư mục `D:\nodejs`
  
<img width="619" height="471" alt="Screenshot 2025-10-22 191427" src="https://github.com/user-attachments/assets/c2e56e02-658c-41c0-8262-5a6b79724b44" />
<img width="614" height="489" alt="Screenshot 2025-10-22 191716" src="https://github.com/user-attachments/assets/9c48dce8-77df-4172-b4ab-5993c0714de1" />
<img width="621" height="481" alt="Screenshot 2025-10-22 191729" src="https://github.com/user-attachments/assets/7fc2d08c-e0be-4f73-823e-e033042139f9" />
<img width="606" height="474" alt="Screenshot 2025-10-22 191736" src="https://github.com/user-attachments/assets/459071b1-4433-4af1-af78-a3f91b59f176" />
<img width="615" height="480" alt="Screenshot 2025-10-22 191742" src="https://github.com/user-attachments/assets/e58cf6d6-498d-4095-b4c6-c984a9416bb6" />
<img width="612" height="484" alt="Screenshot 2025-10-22 191817" src="https://github.com/user-attachments/assets/39b405be-ce34-4452-bb88-7cc2dac4d73a" />
<img width="614" height="481" alt="Screenshot 2025-10-22 191853" src="https://github.com/user-attachments/assets/7d9d1074-bd82-4395-ac96-b0e30805552d" />
<img width="615" height="470" alt="Screenshot 2025-10-22 191905" src="https://github.com/user-attachments/assets/1dc13aa7-135d-44d6-9fbc-05f12ab97679" />
<img width="614" height="480" alt="Screenshot 2025-10-22 191948" src="https://github.com/user-attachments/assets/a37ad3ba-52a2-4929-ad19-eb59a4f359f0" />
<img width="959" height="1019" alt="image" src="https://github.com/user-attachments/assets/945232b3-380f-44c2-893e-61b5dca313b6" />

- Cài đặt nodered:
  + chạy cmd, vào thư mục `D:\nodejs`, chạy lệnh `npm install -g --unsafe-perm node-red --prefix "D:\nodejs\nodered"`
    
  <img width="837" height="315" alt="Screenshot 2025-10-22 204638" src="https://github.com/user-attachments/assets/d93fd7dc-26d2-43cc-a7e1-66cb9d603402" />
  
  + download file: https://nssm.cc/release/nssm-2.24.zip
    giải nén được file nssm.exe
    copy nssm.exe vào thư mục `D:\nodejs\nodered\`
    
  <img width="957" height="958" alt="image" src="https://github.com/user-attachments/assets/1602831e-c8bf-4ef3-8ada-0e242554de80" />
  <img width="958" height="983" alt="image" src="https://github.com/user-attachments/assets/5032ca1d-a0b4-4ff5-af7b-93dd5374b51f" />
  
  + tạo file "D:\nodejs\nodered\run-nodered.cmd" với nội dung (5 dòng sau):
@echo off
REM fix path
set PATH=D:\nodejs;%PATH%
REM Run Node-RED
node "D:\nodejs\nodered\node_modules\node-red\red.js" -u "D:\nodejs\nodered\work" %*

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a8fcbcb4-957d-40f5-9dc9-c02414d5afe8" />

  + mở cmd, chuyển đến thư mục: `D:\nodejs\nodered`
  + cài đặt service `a1-nodered` bằng lệnh: nssm.exe install a1-nodered "D:\nodejs\nodered\run-nodered.cmd"
  + chạy service `a1-nodered` bằng lệnh: `nssm start a1-nodered`
  + 
<img width="759" height="317" alt="Screenshot 2025-10-22 204816" src="https://github.com/user-attachments/assets/c299e0b4-cdfe-4a5c-9745-ee36659449f3" />

### 2.3. Tạo csdl tuỳ ý trên mssql (sql server 2022), nhớ các thông số kết nối: ip, port, username, password, db_name, table_name
<img width="945" height="1008" alt="Screenshot 2025-10-24 154444" src="https://github.com/user-attachments/assets/e3e2e8de-6574-4dfe-ac3c-40192320e04b" />
<img width="954" height="1017" alt="Screenshot 2025-10-24 165502" src="https://github.com/user-attachments/assets/f1de7766-1fda-4a43-8547-872ab6877030" />
<img width="955" height="1022" alt="Screenshot 2025-10-24 165530" src="https://github.com/user-attachments/assets/84d250b1-7a6f-4c25-a30c-813842c1ae84" />
<img width="307" height="388" alt="Screenshot 2025-10-24 181604" src="https://github.com/user-attachments/assets/9381d975-cc02-47f1-884b-ac204397119a" />
<img width="1920" height="1080" alt="Screenshot 2025-10-24 215801" src="https://github.com/user-attachments/assets/1a8b1aa6-f366-4c64-879a-d3cc54109d66" />

+ Sau khi tạo SQL xong ta vào SQL Server Configuration Manager
+ 
<img width="1408" height="718" alt="Screenshot 2025-10-24 220445" src="https://github.com/user-attachments/assets/30ed0eb1-8740-4389-a9ce-d6661a7ea9a4" />

### 2.4. Cài đặt thư viện trên nodered:
- truy cập giao diện nodered bằng url: http://localhost:1880
- 
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4a54e56e-e5a1-44f0-8b8f-60d750167b73" />

- cài đặt các thư viện: node-red-contrib-mssql-plus, node-red-node-mysql, node-red-contrib-telegrambot, node-red-contrib-moment, node-red-contrib-influxdb, node-red-contrib-duckdns, node-red-contrib-cron-plus
  
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b24108fb-7248-4a93-9146-69291b58d6ac" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f7c9f7c0-b50f-41f5-a262-475417990354" />

- Sửa file `D:\nodejs\nodered\work\settings.js` : 
  tìm đến chỗ adminAuth, bỏ comment # ở đầu dòng (8 dòng), thay chuỗi mã hoá mật khẩu bằng chuỗi mới
    adminAuth: {
        type: "credentials",
        users: [{
            username: "admin",
            password: "chuỗi_mã_hoá_mật_khẩu",
            permissions: "*"
        }]
    },   
   với mã hoá mật khẩu có thể thiết lập bằng tool: https://tms.tnut.edu.vn/pw.php
  
<img width="771" height="266" alt="Screenshot 2025-10-24 174035" src="https://github.com/user-attachments/assets/f49ff9f0-a976-4f18-b37a-210862dbd483" />
<img width="878" height="344" alt="Screenshot 2025-10-24 171213" src="https://github.com/user-attachments/assets/2e144799-7380-4463-a3f2-d6619b4094f0" />

- chạy lại nodered bằng cách: mở cmd, vào thư mục `D:\nodejs\nodered` và chạy lệnh `nssm restart a1-nodered`
  khi đó nodered sẽ yêu cầu nhập mật khẩu mới vào được giao diện cho admin tại: http://localhost:1880
  
<img width="950" height="1077" alt="Screenshot 2025-10-24 171944" src="https://github.com/user-attachments/assets/d54b6d50-48c1-4d19-be1e-02ecca9bc142" />

### 2.5. tạo api back-end bằng nodered:
- tại flow1 trên nodered, sử dụng node `http in` và `http response` để tạo api
- thêm node `MSSQL` để truy vấn tới cơ sở dữ liệu
- logic flow sẽ gồm 4 node theo thứ tự sau (thứ tự nối dây): 
  1. http in  : dùng GET cho đơn giản, URL đặt tuỳ ý, ví dụ: /timkiem
  2. function : để tiền xử lý dữ liệu gửi đến
  3. MSSQL: để truy vấn dữ liệu tới CSDL, nhận tham số từ node tiền xử lý
  4. http response: để phản hồi dữ liệu về client: Status Code=200, Header add : Content-Type = application/json
     
<img width="1920" height="1080" alt="Screenshot 2025-10-24 194617" src="https://github.com/user-attachments/assets/5d06bb0d-a695-4e2b-b71a-f6b99dea561b" />
<img width="1920" height="1080" alt="Screenshot 2025-10-24 222014" src="https://github.com/user-attachments/assets/d2df2ac3-f68d-4ec0-b810-76770b3c4161" />
<img width="1920" height="1080" alt="Screenshot 2025-10-24 222027" src="https://github.com/user-attachments/assets/f7ccc81f-34b5-4e0d-b4c3-7ed2dae4aac3" />

### Kết Quả
<img width="1920" height="1080" alt="Screenshot 2025-10-24 222039" src="https://github.com/user-attachments/assets/f3d7cefe-1566-491c-8545-0fb9de7438de" />

### 2.6. Tạo giao diện front-end:
- html form gồm các file : index.html, fullname.js, fullname.css
  cả 3 file này đặt trong thư mục: `D:\Apache24\fullname`
  nhớ thay fullname là tên của bạn, viết liền, ko dấu, chữ thường, vd tên là Đỗ Duy Cốp thì fullname là `doduycop`
  khi đó 3 file sẽ là: index.html, doduycop.js và doduycop.css
- index.html và fullname.css: trang trí tuỳ ý, có dấu ấn cá nhân, có form nhập được thông tin.
- fullname.js: lấy dữ liệu trên form, gửi đến api nodered đã làm ở bước 2.5, nhận về json, dùng json trả về để tạo giao diện phù hợp với kết quả truy vấn của bạn.

<img width="1920" height="1080" alt="Screenshot 2025-10-24 222603" src="https://github.com/user-attachments/assets/efcf8d0e-729e-4442-8206-f3e60d05fce8" />
<img width="1920" height="1080" alt="Screenshot 2025-10-24 222616" src="https://github.com/user-attachments/assets/b798d2d1-ee32-41cc-b7dc-e9b9bd14e149" />
<img width="1920" height="1080" alt="Screenshot 2025-10-24 222625" src="https://github.com/user-attachments/assets/98dbe6b6-d40b-41a4-a4c8-18ad79117f2e" />
<img width="950" height="999" alt="image" src="https://github.com/user-attachments/assets/796433a6-0a97-401b-b65f-c7006d1e973c" />

### Kết Quả

<img width="1920" height="1080" alt="Screenshot 2025-10-24 194604" src="https://github.com/user-attachments/assets/5c9a7d2a-4081-4e89-a950-8ad2459c5df9" />

### 2.7. Nhận xét bài làm của mình:
- Trong quá trình thực hiện bài thực hành, em đã tiến hành cài đặt và cấu hình các phần mềm cần thiết để xây dựng một hệ thống web có khả năng kết nối cơ sở dữ liệu và tạo API. Qua các bước triển khai, em đã hiểu rõ hơn về quy trình thiết lập môi trường làm việc, cách vận hành của từng thành phần trong hệ thống, cũng như mối quan hệ giữa frontend và backend trong mô hình ứng dụng web.
1. đã hiểu quá trình cài đặt các phần mềm và các thư viện như nào?
+ Qua bài làm, em đã nắm được cách cài đặt và cấu hình các công cụ cần thiết như:
+ Apache Web Server: biết cách cài đặt, chỉnh sửa file cấu hình httpd.conf, khai báo đường dẫn tài nguyên, đổi cổng truy cập nếu bị trùng (ví dụ cổng 80), và khắc phục lỗi do IIS chiếm cổng.
+ Node.js và Node-RED: đã hiểu cách cài Node.js để chạy môi trường JavaScript phía server, cài Node-RED để xây dựng luồng xử lý dữ liệu trực quan.
+ SQL Server: biết cách cài đặt, kích hoạt tài khoản đăng nhập sa, tạo cơ sở dữ liệu và các bảng cần thiết, đồng thời hiểu cách mở quyền truy cập từ Node-RED đến SQL Server.
+ Biết cách cài đặt các thư viện mở rộng trong Node-RED như node-red-contrib-mssql-plus, node-red-node-mysql, node-red-dashboard,... để mở rộng chức năng và kết nối cơ sở dữ liệu.
3. đã hiểu cách sử dụng nodered để tạo api back-end như nào?
+ Em đã hiểu cách sử dụng Node-RED để xây dựng API backend thông qua mô hình luồng dữ liệu(flow)gồm nhiều node kết nối với nhau.Cụ thế:
+ Sử dụng node http in để định nghĩa điểm truy cập (endpoint) cho API,
+ Node function để xử lý logic, đọc tham số từ request và tạo truy vấn SQL,
+ Node MSSQL để kết nối và truy vấn dữ liệu từ SQL Server,
+ Cuối cùng là node http response để gửi kết quả trả về cho client ở dạng JSON.
- Thông qua quá trình làm, em đã hiểu được cách luồng xử lý dữ liệu di chuyển qua từng node, cách debug lỗi, kiểm tra log và đảm bảo API hoạt động đúng yêu cầu. Ngoài ra, em cũng biết cách triển khai nhiều API khác nhau trong cùng một flow, ví dụ như API đăng nhập, tìm kiếm hoặc thêm dữ liệu.
3. đã hiểu cách frond-end tương tác với back-end ra sao?
Em đã hiểu rõ mối quan hệ giữa frontend và backend trong mô hình ứng dụng web. Khi người dùng thao tác trên giao diện (frontend), hệ thống sẽ gửi request đến API do Node-RED cung cấp (backend). Backend sẽ xử lý yêu cầu, thực hiện truy vấn SQL, sau đó trả response (dữ liệu JSON) về cho frontend hiển thị kết quả.Qua đó, em hiểu được rằng backend đóng vai trò trung gian xử lý logic và dữ liệu, còn frontend chịu trách nhiệm giao tiếp với người dùng. Việc nắm vững cơ chế này giúp em dễ dàng xây dựng hoặc tích hợp thêm chức năng mới cho hệ thống web sau này.
4. Tự đánh giá và rút kinh nghiệm
  - Bài làm đã giúp em nằm được toàn bộ quy trình thiết lập một hệ thống web đơn giản từ backend đến frontend.
  - Em đã biết cách phân tích lỗi,sửa cấu hình khi gặp các vấn đề như sai thông tin đăng nhập,lỗi kết nối SQL,hay lỗi định nghĩa biến trong Node-RED.
  - Tuy nhiên, trong quá trình làm vẫn có lúc gặp lỗi cú pháp (ví dụ lỗi Invalid property expression) và em đã phải tra cứu, thử nghiệm để tìm ra nguyên nhân. Nhờ đó, em rút ra được kinh nghiệm xử lý lỗi và kiểm tra logic luồng dữ liệu cẩn thận hơn.
  - Bài tập này giúp em hiểu rằng việc lập trình backend không chỉ là viết code mà còn cần kiến thức về hệ thống, mạng, cơ sở dữ liệu và bảo mật.

