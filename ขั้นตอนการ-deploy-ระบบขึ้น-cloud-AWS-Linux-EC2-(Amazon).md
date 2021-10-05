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
แล้วคัดลอกใส่ text ข้างล่างใส่ไฟล์ .env ได้เลย

SECRET=cs360_secret_key
DB_URL=mongodb+srv://admin:1@cluster0.qni0p.mongodb.net/myFirstDatabase?retryWrites=true&w=majority
NODE_ENV=production
CLOUD_NAME=didntasked
CLOUD_API=832747424543347
CLOUD_SECRET=dLc8ip1rrQUAIx85bmttmjGx7kM
REACT_APP_STRIPE_KEY='pk_test_51JYvaEAaHCQK07VH2gEqIiXg0T5HMSaQls57rEVzMFRSLkD0r3dBXx4fRzgeAfP9RoxtGNZ0EQpfbqLiP6aHjxNq00vDYXhkcb'
STRIPE_SECRET_KEY='sk_test_51JYvaEAaHCQK07VHWf9EpEsCN3H1TwV2fatg78pp2YU076mSSpRcfNS9JETicoBUdKT5xycdGaXAdORGTPAxE9eK00bz9WwVoG'

*จัดเรียงบรรทัดให้เหมือนกับรูปด้วยนะครับ

หรือคัดลอกได้จากลิ้งด้านล่าง

[.env](https://raw.githubusercontent.com/homhom2012z/CS360_STINSE_COMMANDS/main/.env)

แล้วใช้คำสั่ง cd ..

10. ให้ permission เพื่อใช้งาน port 80 ด้วยคำสั่ง 

![](https://cdn.discordapp.com/attachments/727415411305349160/894797726871609354/unknown.png)
- sudo yum install libcap2-bin (เปลี่ยน apt-get เป็น yum)
- บรรทัดที่2 copyในlinkเลยครับ
สามารถ copy ได้ที่ : https://bit.ly/39DMMDb

เมื่อทำครบทุกขั้นตอนแล้ว ให้ทำการ cd มาอยู่ที่ directory หลัก(CS360_STINSE) แล้วทำการรันคำสั่ง
* `sudo npm start` ก็สามารถเข้าผ่าน Public IPv4 address ได้

![](https://cdn.discordapp.com/attachments/816625146377928716/890654832984199168/unknown.png)

หน้าเว็ปเมื่อ deploy สำเร็จแล้ว 
![](https://cdn.discordapp.com/attachments/816625146377928716/890655035921428551/unknown.png)
 