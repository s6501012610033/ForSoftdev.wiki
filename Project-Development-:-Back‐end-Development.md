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

3. เขียน API เพื่อสร้าง account ใหม่
![sql14](https://github.com/s6501012610033/ForSoftdev/assets/142330962/3c495e17-505e-4963-8a06-05304a2b8356)
![sql7](https://github.com/s6501012610033/ForSoftdev/assets/142330962/218107e2-fcff-4576-b817-4cbcca5a8213)

4. เขียน API เพื่ออ่านข้อมูลที่มีอยู่ในตาราง
![sql15](https://github.com/s6501012610033/ForSoftdev/assets/142330962/66f78ce0-cabd-4d24-a75d-16f05671591d)
![sql8](https://github.com/s6501012610033/ForSoftdev/assets/142330962/49387cb9-c52c-4e94-a4f3-9f03c023267c)

5. เขียน API เพื่ออัพเดต password
![sql16](https://github.com/s6501012610033/ForSoftdev/assets/142330962/fca83785-f4ad-4bc6-bb6a-fa97750069a9)
![sql10](https://github.com/s6501012610033/ForSoftdev/assets/142330962/616b29f2-4374-448d-bc3a-19028f53cf8c)

6. เขียน API เพื่อลบข้อมูลในตารางที่มีอีเมลที่กำหนด
![sql17](https://github.com/s6501012610033/ForSoftdev/assets/142330962/95afb1e4-de9c-44e3-837a-6885ef4681a8)
![sql18](https://github.com/s6501012610033/ForSoftdev/assets/142330962/4d1db9f8-a194-48ae-9073-90faacd80c5c)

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
