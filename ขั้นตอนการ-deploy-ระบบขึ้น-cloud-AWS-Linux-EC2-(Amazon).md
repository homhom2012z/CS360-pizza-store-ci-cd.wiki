### **วิธีที่ 1 Step by Step**

1. ทำการสร้าง EC2 Instance Amazon Linux 2 AMI (t2.micro)

2. ทำการเพิ่ม Inbound rules ชนิด HTTP 
![](https://cdn.discordapp.com/attachments/816625146377928716/890638387827077200/unknown.png)

3. connect ไปยัง EC2 instance ที่ได้เปิดไว้
![](https://cdn.discordapp.com/attachments/816625146377928716/890639388231491634/unknown.png)

4. อัพเดท instance ด้วย `sudo yum update -y` และทำการลง Git ด้วยคำสั่ง `sudo yum install git -y` 

5. clone website ที่ต้องการ deploy มาลง ด้วยคำสั่ง `git clone https://github.com/homhom2012z/CS360_STINSE.git`

6. ลง Node.js ด้วยคำสั่ง 
* `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash`
*  `. ~/.nvm/nvm.sh`
*  `nvm install node`

7. แก้pathของ node.js และ npm ให้sudoสามารถใช้ได้ 
* `sudo ln -s ~/.nvm/versions/node/v16.10.0/bin/node /bin/node` 
* `sudo ln -s ~/.nvm/versions/node/v16.10.0/bin/npm /bin/npm`

8. cd ไปยัง folder client และพิมพ์  `npm install -f` และ `npm run build`

9. cd ไปยัง folder backend และพิมพ์ `npm install`

9.1. สร้าง Environment Variables (**.env**) ใน folder backend สำหรับการ config ค่าต่างๆของระบบ

![](https://cdn.discordapp.com/attachments/727415411305349160/890689870144622652/unknown.png)

ใช้คำสั่ง nano .env
แล้วคัดลอกจากลิ้งด้านล่างใส่ไฟล์ .env ได้เลย

[.env](https://raw.githubusercontent.com/homhom2012z/CS360_STINSE_COMMANDS/main/.env)

*จัดเรียงบรรทัดให้เหมือนกับรูปด้วยนะครับ

แล้วใช้คำสั่ง cd ..

10. ให้ permission เพื่อใช้งาน port 80 ด้วย 2 คำสั่งนี้
![](https://cdn.discordapp.com/attachments/727415411305349160/894797726871609354/unknown.png)

สามารถ copy ได้ที่ : [Fix port 80](https://raw.githubusercontent.com/homhom2012z/CS360_STINSE_COMMANDS/main/fix_port_80.txt)

เมื่อทำครบทุกขั้นตอนแล้ว ให้ทำการ cd มาอยู่ที่ directory หลัก(CS360_STINSE) แล้วทำการรันคำสั่ง
* `sudo npm start` ก็สามารถเข้าผ่าน Public IPv4 address ได้

![](https://cdn.discordapp.com/attachments/816625146377928716/890654832984199168/unknown.png)

หน้าเว็ปเมื่อ deploy สำเร็จแล้ว

![](https://cdn.discordapp.com/attachments/816625146377928716/890655035921428551/unknown.png)

### **วิธีที่ 2 Oneline command**

** *สำหรับกรณีที่ต้องการใช้คำสั่งบรรทัดเดียว ที่รวมขั้นตอน 1-10* **

`curl -sL -o install.sh https://bit.ly/3a4Bf03 && chmod 775 install.sh && ./install.sh`

- ทำการสร้าง EC2 Instance Amazon Linux 2 AMI (t2.micro)
- ทำการเพิ่ม Inbound rules ชนิด HTTP เลือก CIRD เป็น 0.0.0.0/0
- รัน Instance และเชื่อมต่อกับ Instance
- คัดลอกคำสั่งวาง รอจนกว่าจะขึ้นสถานะ **Server starting**
- พร้อมใช้งาน สามารถเข้าถึงหน้าเว็บไซต์ได้ที่ Public IPV4 address

![](https://media.discordapp.net/attachments/727415411305349160/894954762158608395/unknown.png?width=565&height=676)