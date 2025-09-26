# Local Passport Auth Service
## 1. Cài đặt và chạy server
- Mở cmd, chuyển đến thư mục `local_passport_auth_service`.
- Cài đặt package:
	```bash
	npm install
	```
![alt text](public/image/image1.png)
- Khởi động server:
	```bash
    node app.js
	```
	Server running on `http://localhost:3000`
![alt text](public/image/image2.png)
## 2. Test API với POSTMAN

### a. Register
- **Method:** POST
- **URL:** `http://localhost:3000/auth/register`
- **Body (JSON):**
  ```json
  {
    "username":"admin",
    "password":"12345"
  }
  ```
- **Kết quả thành công:**
  ```json
  { "message": "User registered successfully" }
  ```
  ![alt text](public/image/image3.png)
- **Kiểm tra trong MongoDB:**
  - Mở MongoDB Compass
  - Truy cập database `passport_local_demo`, collection `users`
  - Xác nhận user mới đã được tạo
  ![alt text](public/image/image4.png)
- **Trường hợp lỗi:**
  - Trùng username:
    ```json
    {
    "error": "E11000 duplicate key error collection: passport_local_demo.users index: username_1 dup key: { username: \"admin\" }"
    }
    ```
    ![alt text](public/image/image5.png)

### b.Login
- **Method:** POST
- **URL:** `http://localhost:3000/auth/login`
- **Body (JSON):**
  ```json
  {
    "username":"admin",
    "password":"12345"
  }
  ```
- **Kết quả thành công:**
  ```json
  { "message": "Logged in successfully", "user": { "_id": "...", "username": "admin", "password":"...", "__v": 0} }
  ```
![alt text](public/image/image6.png)
- **Trường hợp lỗi:**
  - Sai username, password:
![alt text](public/image/image7.png)

### c.Logout
- **Method:** GET
- **URL:** `http://localhost:3000/auth/logout`
- **Kết quả thành công:**
  ```json
  { "message": "Logged out" }
  ```
![alt text](public/image/image8.png)
### d. Lấy thông tin profile (profile)
- **Method:** GET
- **URL:** `http://localhost:3000/auth/profile`
- **Kết quả thành công (đã đăng nhập):**
  ```json
  { "message": "Profile data", "user": { "_id": "...", "username": "admin","password":"...","__v": 0} }
  ```
![alt text](public/image/image10.png)
- **Trường hợp lỗi (chưa đăng nhập):**
  ```json
  { "message": "Not authenticated" }
  ```
![alt text](public/image/image9.png)
