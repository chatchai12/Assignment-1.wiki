
## ขั้นตอนการติดตั้ง **Jenkins**


### ขั้นตอนที่ 1 
ทำการดาวน์โหลด **Jenkins** จาก https://www.jenkins.io/download/
โดยเลือก **Download Jenkins version for : Windows** (ในกรณีที่ใช้ระบบปฏิบัติการ Windows)
	

	
(ในที่นี้ใช้ version 2.281)

	> หากในเครื่องไม่มี JRE ต้องทำการติดตั้ง JRE ก่อน โดยสามารถดูได้จาก cmd และพิมพ์ java
	> โดยสามารถดาวน์โหลดได้จาก https://www.oracle.com/java/technologies/javase-jre8-downloads.html
	> เมื่อติดตั้งเสร็จแล้วให้ทำการ **PATH** ที่อยู่ของ Java แล้วรีสตาร์ทเครื่อง
	


	
### ขั้นตอนที่ 2
เมื่อทำการดาวน์โหลดเสร็จแล้วให้ทำการติดตั้ง 


![](https://github.com/chatchai12/Assignment-1/blob/main/image_jenkins/1.jpg)
>ดาวโหลดส่วนเกี่ยวข้อง



![](https://github.com/chatchai12/Assignment-1/blob/main/image_jenkins/2.jpg)
>การ pull git


![](https://github.com/chatchai12/Assignment-1/blob/main/image_jenkins/3.jpg)
>ตั้งค่าเวลาการ ดึง


![](https://github.com/chatchai12/Assignment-1/blob/main/image_jenkins/4.jpg)
>ติดตั้ง Robot framework plugin


![](https://github.com/chatchai12/Assignment-1/blob/main/image_jenkins/5.jpg)
>หากสำเร็จจะขึ้น succeed

![](https://github.com/chatchai12/Assignment-1/blob/main/image_jenkins/6.jpg)
> คลิก pull 
![](https://github.com/chatchai12/Assignment-1/blob/main/image_jenkins/7.jpg)
>หาก pull สำเร็จจะขึ้นสีฟ้า
![](https://github.com/chatchai12/Assignment-1/blob/main/image_jenkins/8.jpg)
>ไฟล์ที่ถูก pull มาจาก git