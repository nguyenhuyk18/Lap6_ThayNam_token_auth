# 🍪 LAP 6 - JSON WEB TOKEN AUTH

---

## 🅰️ CÂU A  

### 🚫 Truy cập `/api/auth/profile` khi chưa có token
- Router này được bảo vệ bởi middleware check login.  
- Middleware sẽ kiểm tra request gửi về có token không, nếu có token thì kiểm tra token có hợp lệ hay không.  

![code in project](image/image1.png)  

**Kết quả:**  
![using postman test](image/image2.png)  
- Vì chưa có token → trả về **invalid token**.  

---

## 🅱️ CÂU B  

### 📝 Đăng ký tài khoản
- Code đăng ký tài khoản:  
![code in project](image/image3.png)  

### 🧪 Test đăng ký bằng Postman với URI `/api/auth/register`  
![using postman to test](image/image4.png)  

### 🗄️ Kiểm tra database xem đã có dữ liệu chưa  
![using postman to test](image/image5.png)  

---

## 🅲 CÂU C  

### 🔑 Đăng nhập
- Code đăng nhập:  
![code in project](image/image6.png)  

### 🧪 Test đăng nhập bằng Postman với URI `/api/auth/login`  
![code in project](image/image7.png)  

**Kết quả:**  
- Trả về **mã token**.  
- Client giữ token này và **gửi mỗi request qua headers** để server xác thực bằng khóa bí mật.  

---

## 🅳 CÂU D  

### 👤 Truy cập URI `/api/auth/profile` với token
- Copy token và đặt vào **Bearer Token** ở Postman.  
![using postman to test](image/image8.png)  

### 🧪 Chạy và xem kết quả  
![using postman to test](image/image9.png)  

---
