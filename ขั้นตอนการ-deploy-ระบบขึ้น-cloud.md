1. ทำการสร้าง EC2 Instance Amazon Linux 2 AMI (t2.micro)

2. ทำการเพิ่ม Inbound rules ชนิด HTTP 
![](https://cdn.discordapp.com/attachments/816625146377928716/890638387827077200/unknown.png)

3. connect ไปยัง EC2 instance ที่ได้เปิดไว้
![](https://cdn.discordapp.com/attachments/816625146377928716/890639388231491634/unknown.png)

4. อัพเดท instance ด้วย `sudo yum update -y` และทำการลง Git ด้วยคำสั่ง `sudo yum install git -y` 

5. clone website ที่ต้องการ deploy มาลง ด้วยคำสั่ง `git clone https://github.com/homhom2012z/CS360_STINSE.git`

6. เปลี่ยน directory ไปที่ backend ใน folder ที่ clone มาด้วยคำสั่ง `cd CS360_STINSE/backend`

7. ลง Node.js ด้วยคำสั่ง 

7.1 `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash`

7.2 `. ~/.nvm/nvm.sh`

7.3 `nvm install node`

8. แก้pathของnode.js และ npmให้sudoสามารถใช้ได้ 
`sudo ln -s ~/.nvm/versions/node/v16.10.0/bin/node /bin/node`
`sudo ln -s ~/.nvm/versions/node/v16.10.0/bin/npm /bin/npm`

 