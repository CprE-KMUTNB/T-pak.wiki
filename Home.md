# Welcome to the T-pak wiki!
สำหรับการทำงานของทีมเรานะครับ เราจะใช้ stack ที่เรียกกันว่า MERN stack ซึ่งหาได้จากแหล่งอ้างอิงของตัวเว็ป mongoDB ซึ่งทางเว็ปแนะนำว่าถ้าใช้ FrameWork ทั้ง 4 ตัวนี้สามารถทำ Webapp ได้อย่างง่าย เพราะว่า 1.เป็นภาษา Javascript เพียงภาษาเดียว สามารถประยุกต์พัฒนาระบบต่างได้ 2.สามารถเชื่อมเข้ากันได้กับทุก Framework ที่กล่าวมาข้างต้น MERN stack ย่อมาจากอะไร MERN stack ประกอบไปด้วย 1.mongoDB 2.ExpressJs 3.NodeJs 4.ReactJS แต่ละตัวทำหน้าที่อะไรบ้าง เรามาดูและติดตั้งไปด้วยกันนะครับ

<img width="596" alt="Screen Shot 2565-08-14 at 14 08 13" src="https://user-images.githubusercontent.com/93921963/184526369-75281bba-5377-488b-8bfb-f24b5d4af0ae.png">



##  **Node.js** 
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
----
## React.Js
>เป็น Front-End Framework ที่ใช้ภาษา Javascript มาประยุกต์ในการทำ ซึ่งสามารถ นำไปใช้กับการเขียน Website Webappication ได้ โดยมีข้อดีคือ 1.เรียนรู้ง่าย เป็นภาษา Javascript ที่สามารถ นำไปต่อยอดใน Framework อื่นๆ ที่ทำหน้าที่ต่างๆได้เช่น NodeJs VueJs ExpressJs AngularJs เป็นต้น 2.เรียนรู้ได้เร็วโดย ReactJs เป็นภาษาที่มี library ที่จัดการในส่วนของการแสดงผลเท่านั้น โดยเฉพาะ View ที่อยู่ใน MVC (Model, View, Controller) ทำให้นักพัฒนา ใช้เวลาศึกษาไม่นานก็สามารถพัฒนาเว็บไซต์ได้ . 

## การติดตั้ง ReactJS
1. สร้าง folder ที่จะจัดเก็บงาน
<img width="622" alt="Screen Shot 2565-08-13 at 23 19 13" src="https://user-images.githubusercontent.com/93921963/184502378-21abe759-1e6c-4391-a22d-cedaf0929d03.png">

ในตัวอย่างจะสาธิตการติดตั้งในโฟลเดอร์ Documents -> GitHub -> T-pak
หลังจากขั้นตอนนี้ให้เปิด terminal ขึ้นมาหลังจากนั้นให้ใช้คำสั่ง cd (change directory) เพื่อเปลี่ยนตำแหน่งไฟล์ให้เป็น folder ที่เราสร้างไว้ ดังตัวอย่าง
