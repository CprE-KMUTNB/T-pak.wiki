# Welcome to the T-pak wiki!
## MERN Stack
สำหรับการทำงานของทีมเรานะครับ เราจะใช้ stack ที่เรียกกันว่า MERN stack ซึ่งหาได้จากแหล่งอ้างอิงของตัวเว็ป mongoDB ซึ่งทางเว็ปแนะนำว่าถ้าใช้ FrameWork ทั้ง 4 ตัวนี้สามารถทำ Webapp ได้อย่างง่าย เพราะว่า 1.เป็นภาษา Javascript เพียงภาษาเดียว สามารถประยุกต์พัฒนาระบบต่างได้ 2.สามารถเชื่อมเข้ากันได้กับทุก Framework ที่กล่าวมาข้างต้น MERN stack ย่อมาจากอะไร MERN stack ประกอบไปด้วย 1.mongoDB 2.ExpressJs 3.NodeJs 4.ReactJS แต่ละตัวทำหน้าที่อะไรบ้าง เรามาดูและติดตั้งไปด้วยกันนะครับ

<img width="596" alt="Screen Shot 2565-08-14 at 14 08 13" src="https://user-images.githubusercontent.com/93921963/184526369-75281bba-5377-488b-8bfb-f24b5d4af0ae.png">

----

# **Node.js** 
เรามาเริ่มจากการติดตั้ง NodeJs ใน mac-os กันก่อนนะครับ (เนื่องจากทีมผมใช้ mac-os ในการทำงานเป็นหลัก)
> Node.JS คือสภาพแวดล้อมการทำงานของภาษา JavaScript นอกเว็บเบราว์เซอร์ สามารถใช้ Node.js ในการพัตนาแอพพลิเคชันแบบ Command line แอพพลิเคชัน Desktop หรือแม้แต่เว็บเซิร์ฟเวอร์ได้ โดยที่ Node.js จะมี APIs ที่เราสามารถใช้สำหรับทำงานกับระบบปฏิบัติการ เช่น การรับค่าและการแสดงผล การอ่านเขียนไฟล์ และการทำงานกับเน็ตเวิร์ก เป็นต้น

## การติดตั้ง NodeJs
> 1. เข้าไปที่เว็ปไซต์ NodeJs 
> https://nodejs.org/en/

<img width="967" alt="Screen Shot 2565-08-13 at 23 02 02" src="https://user-images.githubusercontent.com/93921963/184501787-e57018fd-f4d2-4cd0-bf38-c07ba431d4bc.png">


>2. ทำการเลือกหัวข้อ 

<img width="255" alt="Screen Shot 2565-08-13 at 23 04 06" src="https://user-images.githubusercontent.com/93921963/184501869-ce361f3e-1d28-4629-91c2-e589a89a2539.png">


>3. จากนั้น install ตามลำดับ

<img width="617" alt="Screen Shot 2565-08-09 at 14 28 26" src="https://user-images.githubusercontent.com/93921963/184501908-526a1621-2abf-4385-81d7-a05ee95c67e3.png">


>4. หลังจากนั้นเข้าไปที่ Command-line แล้วพิมพ์คำสั่งดังนี้

`node-v`

เพื่อเป็นการเช็คเวอร์ชั่นของ NodeJs และ พิมคำสั่ง

`npm-v`

เพื่อเป็นการเช็คเวอร์ชั่นของ Node Package Manager

<img width="380" alt="Screen Shot 2565-08-13 at 22 53 36" src="https://user-images.githubusercontent.com/93921963/184501503-6baebaf4-24b7-47ec-9a29-9996ff986c99.png">

เพียงเท่านั้นก็เป็นอันเสร็จสิ้นในการติดตั้ง NodeJs และ Node Package Maneger

---
# **React.Js**
>เป็น Front-End Framework ที่ใช้ภาษา Javascript มาประยุกต์ในการทำ ซึ่งสามารถ นำไปใช้กับการเขียน Website Webappication ได้ โดยมีข้อดีคือ 1.เรียนรู้ง่าย เป็นภาษา Javascript ที่สามารถ นำไปต่อยอดใน Framework อื่นๆ ที่ทำหน้าที่ต่างๆได้เช่น NodeJs VueJs ExpressJs AngularJs เป็นต้น 2.เรียนรู้ได้เร็วโดย ReactJs เป็นภาษาที่มี library ที่จัดการในส่วนของการแสดงผลเท่านั้น โดยเฉพาะ View ที่อยู่ใน MVC (Model, View, Controller) ทำให้นักพัฒนา ใช้เวลาศึกษาไม่นานก็สามารถพัฒนาเว็บไซต์ได้ . 

## การติดตั้ง ReactJS

>1. สร้าง folder ที่จะจัดเก็บงาน

<img width="622" alt="Screen Shot 2565-08-13 at 23 19 13" src="https://user-images.githubusercontent.com/93921963/184502378-21abe759-1e6c-4391-a22d-cedaf0929d03.png">


>ในตัวอย่างจะสาธิตการติดตั้งในโฟลเดอร์ Documents -> GitHub -> T-pak
หลังจากขั้นตอนนี้ให้เปิด terminal ขึ้นมาหลังจากนั้นให้ใช้คำสั่ง cd (change directory) เพื่อเปลี่ยนตำแหน่งไฟล์ให้เป็น folder ที่เราสร้างไว้ ดังตัวอย่าง


<img width="613" alt="Screen Shot 2565-08-14 at 14 11 19" src="https://user-images.githubusercontent.com/93921963/184526450-d6624b32-fcba-4480-a1c5-5c9c1eea161f.png">


>2 จากนั้นให้พิมพ์คำสั่งดังนี้

`nix create-react-app my-app`

`cd my-app`

`npm start`


<img width="616" alt="Screen Shot 2565-08-14 at 14 14 38" src="https://user-images.githubusercontent.com/93921963/184526534-05a87491-3ee7-4ab6-8842-edaad34bd9a1.png">


>หลังจากนั้นเราจะได้หน้า server local ของทาง ReactJS มาเป็นที่เรียบร้อย เป็นอันเสร็จสิ้นในการติดตั้ง ReactJs เราสามารถดูโค้ดได้จาก Folder ที่เราเลือก save ไฟล์งาน



<img width="613" alt="Screen Shot 2565-08-14 at 14 16 29" src="https://user-images.githubusercontent.com/93921963/184526587-3e8c2fc6-8c47-471f-9e25-9e2a6b187e0a.png">


ตัวอย่างไฟล์ code ที่เกิดจากการสร้าง ReactJs สามารถเปิดเข้าไปแก้ได้โดยใช้ vs-code หลังจากนั้นเลือกเข้าถึง folder นี้ได้เลย

----

# **Express.JS**
Express.js หรือ Express นั้นเป็นเว็บเฟรมเวิร์คจาก NPM ที่ใช้สำหรับพัฒนาเว็บแอพพลิเคชันหรือเว็บไซต์บน Node.js ที่ทำงานที่ฝั่งของ Backend ตัวของเฟรมเวิร์คนั้นถูกพัฒนามาจากโมดูล http ซึ่งเป็นโมดูลของ Node.js เอง
## การติดตั้ง ExpressJS
> การติดตั้ง expressJS ให้ใช้คำสั่งดังนี้
`npm install  express`

<img width="617" alt="Screen Shot 2565-08-14 at 14 23 02" src="https://user-images.githubusercontent.com/93921963/184526780-227bc9bd-7c58-416b-bfce-b76809034526.png">

เพียงเท่านี้เราก็จะมี stack ทั้ง 3 ตัว nodeJS reactJs และ expressJs เดี๋ยวต่อไปเรามาลง mongoDB กันครับ

----

# **MongoDB**

MongoDB เป็น open-source document database ประเภทหนึ่ง โดยเป็น database แบบ NoSQL Database จะไม่มีการใช้คำสั่ง SQL และจัดเก็บข้อมูลเป็นแบบ JSON (JavaScript Object Notation) ซึ่งจะเก็บค่าเป็น key และ value โดยจุดเด่นอยู่ที่ความเร็วในการทำงานเป็นหลัก

## การติดตั้ง MongoDB
>1. ติดตั้ง MongoDB ในขั้นตอนนี้จะเป็นการเตรียมพร้อมสำหรับการใช้งาน MongoDB โดยการติดตั้งลงในเครื่องของเราก่อน

<img width="490" alt="Screen Shot 2565-08-14 at 14 29 38" src="https://user-images.githubusercontent.com/93921963/184526986-38738cb0-9f3a-4252-b694-ebba40600b52.png">

>2. Mongo DB  จะมีการเก็บไฟล์ฐานข้อมูลไว้ที่โฟลเดอร์ data/db ซึ่งตอนแรกเราจะไม่มีโฟลเดอร์นี้
ให้เราRun คำสั่งนี้ใน Terminal 


<img width="336" alt="Screen Shot 2565-08-14 at 14 31 40" src="https://user-images.githubusercontent.com/93921963/184527029-81fe7e6b-c243-485a-bd58-2c49b9e3fa59.png">


เพียงเท่านี้เราก็จะมีครบทุกองค์ประกอบที่จะใช้ในการพัฒนา Webappication เรียบร้อยทั้ง ReactJs,NodeJs,ExpressJs และ MongoDb หรือเรียกกันว่า MERN stack นั่นเองครับ

----

# Web design

ในส่วนต่อไปคือส่วนการ Design หน้าตาของ Web หรือเรียกกันว่า UI ทางเราขอแนะนำ Web สำหรับการพัฒนา UI ชื่อว่า **Figma**

## **Figma**
Figma เป็น Webapp ที่นักพัฒนา UI เลือกใช้เป็นส่วนหลักโดยมีข้อดีก็คือ 

1.พัฒนาบนเว็ปได้ ไม่ต้องลงโปรแกรมเพิ่มหมายความว่า ไม่ว่าจะใช้ OS ใด ก็สามารถเข้ามาพัฒนา UI ได้ เพราะใช้งานบนเว็ปไซต์ 

2.สามารถพัฒนาพร้อมกันได้หลายคน มีการแชร์ Workspace ให้กับทีมได้ เข้ามาแก้ไขได้พร้อมกัน และแสดงผลแบบ Real-time ทำให้งานเสร็จไวขึ้น

3.สามารถ Export เป็นไฟล์ CSS HTML นำไปใช้กับการเขียนเว็ปไซต์บน ReactJs ได้ทันที

4.มีฟังก์ชั่นการจำลอง prototype สามารถทดลองวัดขนาดสเกลกับหน้าจอจริง และสามารถจำลองการเปลี่ยนหน้าต่างหรือ transition ได้

## การติดตั้ง figma
> 1.เพียงแค่เข้าเว็ป figma link:https://www.figma.com/

> 2.ทำการสมัครลงทะเบียน ฟรี

> 3.ไปที่หน้า New design file

<img width="625" alt="Screen Shot 2565-08-14 at 14 52 14" src="https://user-images.githubusercontent.com/93921963/184527639-5e8ca182-fbb1-4a3c-929c-530953ec88b4.png">

> 4.ไปที่หน้า Frame แล้วสร้างกรอปขึ้นมา กำหนดขนาด 1920*1080 ตาม design หน้าจอ


<img width="626" alt="Screen Shot 2565-08-14 at 14 42 59" src="https://user-images.githubusercontent.com/93921963/184527351-0ea00778-0ce8-4cee-90aa-f5385a681a41.png">


เพียงเท่านี้เป็นอันเสร็จสิ้น การติดตั้ง และตั้งค่าเว็ปออกแบบ UI ที่ใช้งานง่าย

----

# Cloud for App Deployment

ทางทีมเราจะใช้ **Heroku** โดยข้อดีของ Heroku คือ Deploy ฟรีสำหรับการทดลอง และรองรับการใช้งานหลากหลายภาษา และรองรับการใช้งาน database ที่มากมาย

## การติดตั้ง Heroku

> 1.เข้าไปที่เว็ปไซต์ Heroku link:https://www.heroku.com/

> 2.สมัคร user account ฟรี

> 3.หลังจากนั้นเข้าสู่หน้า Deploy project ได้เลย


<img width="577" alt="Screen Shot 2565-08-14 at 14 46 42" src="https://user-images.githubusercontent.com/93921963/184527447-3b242503-cbd8-4abd-93eb-642017bed94a.png">

เพียงเท่านี้เป็นอันเสร็จสิ้นในการสมัครและพร้อมที่จะใช้งาน Cloud Heroku

----

## **Text Editor**

การติดตั้ง Visual Studio Code 
>สามารถดาวนโหลดได้จาก link โดยตรงจากทางเว็ปได้เลย

https://code.visualstudio.com/

![Screen Shot 2565-08-14 at 14 48 51](https://user-images.githubusercontent.com/93921963/184527534-ce71a936-9b7e-4fa7-bee0-d35e302bb6a7.png)

# **Source code control**

**Github (GitHub Desktop)**
เราใช้ GitHub desktop ในการอัปเดตโค๊ดลง githubเพื่อให้เพื่อนร่วมทีม สามารถนำ code ที่เราอัพเดทแล้วไปใช้งานต่อได้เลย


![Screen Shot 2565-08-14 at 15 07 59](https://user-images.githubusercontent.com/93921963/184528174-d6760484-5ab1-474d-a124-36de0fc472f5.png)



