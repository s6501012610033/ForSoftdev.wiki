# การติดตั้ง xampp

1. ไปที่เว็บไซต์ของ [xampp](https://www.apachefriends.org/download.html) แล้วเลือกดาวน์โหลด version ที่เหมาะสมกับอุปกรณ์ของตัวเอง
![sql1](https://github.com/s6501012610033/ForSoftdev/assets/142330962/1405a52b-9272-4315-bc73-5b50ed0e01d4)

2. เปิดไฟล์ที่ดาวน์โหลดเสร็จแล้ว และกด Next ไปเรื่อย ๆ
![sql2](https://github.com/s6501012610033/ForSoftdev/assets/142330962/9158eea0-b86b-4dd3-ac0c-cdea284ecb9e)
![sql3](https://github.com/s6501012610033/ForSoftdev/assets/142330962/206fb53f-a3cf-4b09-a459-2745a9c14e0a)

3. เมื่อเสร็จสิ้นก็จะขึ้นหน้าดังกล่าว
![sql4](https://github.com/s6501012610033/ForSoftdev/assets/142330962/088063bb-99d9-40de-a1b6-4a4bdc67b0e5)

# การเขียน SQL และ API

1. สร้างตาราง account เพื่อเก็บข้อมูลบัญชีของผู้ใช้งานทั้งหมด โดยมี ACCOUNT_ID เป็น PRIMARY KEY, ACCOUNT_EMAIL ใช้เก็บอีเมลของผู้ใช้, ACCOUNT_PASSWORD ใช้เก็บพาสเวิร์ดของผู้ใช้, WEIGHT ใช้เก็บน้ำหนักของผู้ใช้, HEIGHT ใช้เก็บส่วนสูงของผู้ใช้, BUST ใช้เก็บขนาดหน้าอกของผู้ใช้, WAIST ใช้เก็บรอบเอวของผู้ใช้, HIP ใช้เก็บขนาดสะโพกของผู้ใช้ และ IS_PREMIUM ใช้เก็บข้อมูลว่าผู้ใช้ใช้เวอร์ชั่น premium อยู่หรือไม่
![sql12](https://github.com/s6501012610033/ForSoftdev/assets/142330962/6ce97b5f-6fc3-4acd-acc4-75972c5c0b4a)

2. สร้างตาราง premium เพื่อเก็บข้อมูลของผู้ใช้งานที่สมัคร premium หรือเคยสมัครมาก่อน โดยมี ACCOUNT_ID เป็น PRIMARY KEY เชื่อมกับตาราง account, PAYMENT_METHOD ใช้เก็บข้อมูลว่าผู้ใช้เลือกชำระเงินช่องทางไหน, STATUS ใช้เก็บข้อมูลว่าผู้ใช้สมัคร premium อยู่หรือยกเลิก โดยจะแยกกับ IS_PREMIUM ของตารางที่แล้วเนื่องจากถึงผู้ใช้จะยกเลิก premium แล้วก็ยังคงใช้เวอร์ชั่น premium ได้จนกว่าจะหมดรอบบิล และ NEXT_BILL_DATE ใช้เก็บข้อมูลวันที่ที่จะตัดเงินอัตโนมัติของรอบถัดไป
![sql13](https://github.com/s6501012610033/ForSoftdev/assets/142330962/06ff5bfb-1335-460b-8b91-d78cf74d49dd)

3. เขียน API เพื่อเชื่อมกับหน้า Sign up เพื่อใช้ในการสมัครบัญชีใหม่ โดยตรวจสอบว่ามีอีเมลดังกล่าวใน database รึยัง แล้วจึงตรวจสอบว่า password และ confirm password ตรงกันหรือไม่ ถ้าตรงกันก็จะบันทึกข้อมูลลงฐานข้อมูล
![sql28](https://github.com/s6501012610033/ForSoftdev/assets/142330962/a61d8284-d7eb-40ed-badb-31f8013fb1e1)
![sql29](https://github.com/s6501012610033/ForSoftdev/assets/142330962/9c986964-e57e-4cbb-b276-c36386c25bba)

4. เขียน API เพื่อเชื่อมกับหน้า Login เพื่อใช้ในการลงชื่อเข้าใช้ โดยตรวจสอบว่ามีอีเมลดังกล่าวอยู่ใน database หรือไม่แล้วจึงตรวจสอบว่า password ตรงกับในฐานข้อมูลหรือไม่ ถ้าตรงกันก็จะ Login เสร็จสิ้น
![sql30](https://github.com/s6501012610033/ForSoftdev/assets/142330962/50d34380-0a27-492c-9a01-ed605796dc86)

5. เขียน API เพื่อเชื่อมกับหน้า Login เพื่อใช้ในปุ่ม forgot password โดยจะตรวจสอบว่ามีอีเมลดังกล่าวอยู่ในฐานข้อมูลหรือ ถ้ามีก็จะไปยังหน้า Verify reset password code ได้ และส่งรหัส OTP ไปทางอีเมล
![sql31](https://github.com/s6501012610033/ForSoftdev/assets/142330962/ab61b701-3243-41bb-81e9-080248f00eb6)

6. เขียน API เพื่อเชื่อมกับหน้า Verify reset password code เพื่อใช้ในการตรวจสอบ OTP โดยจะตรวจสอบว่า OTP ที่ผู้ใช้ใส่มาถูกต้องหรือไม่ ถ้าถูกต้องจึงจะไปหน้า Reset password ได้
![sql32](https://github.com/s6501012610033/ForSoftdev/assets/142330962/40f0f1d7-500a-4a0b-bac7-5b920cae263a)

7. เขียน API เพื่อเชื่อมกับหน้า Reset password เพื่อใช้ในการเปลี่ยนรหัสผ่านใหม่ โดยจะตรวจสอบว่า password และ confirm password ตรงกันหรือไม่ ถ้าตรงก็จะเปลี่ยนรหัสผ่านใหม่ได้
![sql34](https://github.com/s6501012610033/ForSoftdev/assets/142330962/ae4677c4-d3a7-4ca7-a773-d2aa3dc1b30a)

# การทดสอบระบบ

1. การ Filter เลือกเฉพาะบัญชีที่ใช้เวอร์ชั่น premium (หรือ IS_PREMIUM = 1)เท่านั้น
![sql19](https://github.com/s6501012610033/ForSoftdev/assets/142330962/b678b6a3-f9b6-4a3d-875e-0f8d02afae35)
![sql20](https://github.com/s6501012610033/ForSoftdev/assets/142330962/151367e3-a7cc-42db-8d64-d9892a29e0ba)
![sql21](https://github.com/s6501012610033/ForSoftdev/assets/142330962/3945b272-f420-4b7f-8c1e-807af6c9b3c6)

2. การ Join สองตาราง เพื่อเลือกเฉพาะบัญชีที่สมัคร premium หรือเคยสมัคร
![sql22](https://github.com/s6501012610033/ForSoftdev/assets/142330962/abfd92ad-ee2a-498f-925a-19e3eea04c9e)
![sql23](https://github.com/s6501012610033/ForSoftdev/assets/142330962/fac3ad89-689f-4751-8d77-32af4d983649)
![sql24](https://github.com/s6501012610033/ForSoftdev/assets/142330962/496bf2a4-bdb9-4e8e-8b3e-6c39a87362a1)

3. การ Format ข้อมูลด้วย Special Function โดยให้ NEXT_BILL_DATE เป็นอีก 28 วันข้างหน้าจากปัจจุบัน
![sql25](https://github.com/s6501012610033/ForSoftdev/assets/142330962/786af343-0066-404b-be7f-1439492fbc98)
![sql27](https://github.com/s6501012610033/ForSoftdev/assets/142330962/dd05a636-3a00-4f5c-8198-8cbfc65fd1ed)
