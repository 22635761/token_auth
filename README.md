# Token Auth (JWT Authentication)

Ứng dụng minh họa xác thực bằng **JSON Web Token (JWT)** với Node.js, Express và MongoDB.

---

## 🚀 Cách chạy

1. Cài dependencies:
   ```bash
   npm install

Khởi động server:

node app.js

go to profile

![alt text](public/img/prf_f.png)

=> hiển thi lỗi 
{
    "error": "Invalid token"
}


1. Đăng ký

POST /api/auth/register

Body:

{
  "username": "admin",
  "email": "admin@gmail.com",
  "password": "12345"
}


Response:

{ "message": "User registered successfully!" }

![alt text](public/img/register.png)

2. Đăng nhập

POST /api/auth/login

Body:

{
  "email": "admin@gmail.com",
  "password": "12345"
}


Response:

{
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY4ZDdkMmYzMzE3ODU2OTAyN2U3NWEzNSIsImlhdCI6MTc1ODk3NDg4NCwiZXhwIjoxNzU4OTc4NDg0fQ.T8AK78Fzp_IlqBaYE07x83W-NDwjhHge04p7224hXK4"
}

![alt text](public/img/login.png)


![alt text](public/img/token_db.png)
3. Profile (protected route)

GET /api/auth/profile

Header:

Authorization: Bearer <token>


Response:

{
  "_id": "652f0e1d9e12abc1234",
  "username": "admin",
  "email": "admin@gmail.com"
}

![alt text](public/img/profile.png)


Question: Modify code to make token expried?

📌 Cách làm token hết hạn

Bạn chỉ cần chỉnh giá trị expiresIn. Ví dụ:

1. Hết hạn nhanh để test (ví dụ 60 giây)
const token = jwt.sign({ id: user._id }, 'secretKey', { expiresIn: '60s' });

2. Hết hạn sau 5 phút
const token = jwt.sign({ id: user._id }, 'secretKey', { expiresIn: '5m' });

3. Hết hạn sau 1 ngày
const token = jwt.sign({ id: user._id }, 'secretKey', { expiresIn: '1d' });