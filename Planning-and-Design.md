# Planning

## Project Manager  
Trello: https://trello.com/b/fynmhYgD/sdte

## Pages
  * index
  * checkQR
  * Register

## User Flow
* ผู้ใช้งานหลัก -> หน้าแรก -> หน้าสำหรับลงทะเบียนชีดวัคซีน
* ผู้ใช้งานหลัก -> หน้าแรก -> หน้าสำหรับตรวจสอบ QR Code

### Main Page
> เป็นหน้าแรกที่ User จะได้เจอเมื่อเข้ามาในเว็บไซต์ ทำหน้าที่เป็นหน้าหลักในการเชื่อมไปยังหน้าอื่นๆต่อไป

ประกอบไปด้วยปุ่ม 2 ปุ่มที่สำคัญ คือ
* ปุ่มเลือกลงทะเบียนวัคซีน โดยเมื่อกดจะแสดงผลไปที่หน้า ลงทะเบียน
* ปุ่มตรวจสอบ QR Code สำหรับชีดวัคซีน โดยเมื่อกดจะไปหน้าตรวจสอบ QR 

***

### Register
> เป็นหน้าที่เข้ามาหลังจากการกดปุ่ม ลงทะเบียนฉีดวัคซีน ซึ่งจะให้กรอกข้อมูลส่วนตัวของผู้ใช้

องค์ประกอบที่สำคัญ คือ
* Form ของเหล่าตัวกรองต่าง โดยจะมาในรูปแบบของ Input Field และ Text Area
* ปุ่มย้อนกลับ ทำหน้าที่เป็นปุ่มสำหรับย้อนกลับไปที่หน้า Main Page

ข้อมูลที่ต้องใช้สำหรับหน้านี้ 
* ข้อมูลส่วนตัวของผู้ใช้สำหรับลงทะเบียนฉีดวัคซีน

***

### Check QR
> เป็นหน้าที่จะแสดงผลหลังจากใส่ข้อมูลที่มีอยู่ในระบบเพื่อตรวจสอบ QR Code สำหรับการยืนยันเข้ารับการฉีดวัคซีน

องค์ประกอบที่สำคัญ คือ 
* Input Field, Text area, Button และ หน้าสำหรับแสดงผล

ข้อมูลที่ต้องใช้สำหรับหน้านี้ 
* ข้อมูลส่วนตัวที่ผู้ใช้ได้รับจากการลงทะเบียน

***

## Technical
### Frontend
* HTML
* CSS
* Bootstrap 
* Vue.js
* Axios

<img src="https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/logo/html.png?raw=true" height="150">
<img src="https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/logo/CSS3_logo_and_wordmark.svg(1).png?raw=true" width="100">
<img src="https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/logo/bootstrap-stack.png?raw=true" width="120">
<img src="https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/logo/vue-logo.png?raw=true" width="120">

***

> ### Backend

* Node.js
* Express.js
  
![BackendLogo](https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/logo/backend-logo.png)
  
<table>
<tbody>
<tr>
    <td>End Point</td>
    <td>"/read/getAll"</td>
  </tr>
  <tr>
    <td>Port</td>
    <td>3000</td>
  </tr>
  <tr>
    <td>Request</td>
    <td>GET</td>
  </tr>
  <tr>
    <td>Parameters</td>
    <td>-</td>
  </tr>
  <tr>
    <td>Response</td>
    <td>JSON Array[Object]</td>
  </tr>
  <tr>
    <td rowspan="4">Status Message<br></td>
    <td>200 OK</td>
  </tr>
  <tr>
    <td>400 Bad Request: เกิดปัญหาเกิดขึเน</td>
  </tr>
  <tr>
    <td>500 Internal Server Error: หาก Server backend เกิดข้อผิดพลาด</td>
  </tr>
</tbody>
</table>  

<table>
<tbody>
<tr>
    <td>End Point</td>
    <td>"/read/getOne"</td>
  </tr>
  <tr>
    <td>Port</td>
    <td>3000</td>
  </tr>
  <tr>
    <td>Request</td>
    <td>GET</td>
  </tr>
  <tr>
    <td>Parameters</td>
    <td>{ fullName: <String> }</td>
  </tr>
  <tr>
    <td>Response</td>
    <td>JSON[Object]</td>
  </tr>
  <tr>
    <td rowspan="4">Status Message<br></td>
    <td>200 OK</td>
  </tr>
  <tr>
    <td>400 Bad Request: เกิดปัญหาเกิดขึเน</td>
  </tr>
  <tr>
    <td>500 Internal Server Error: หาก Server backend เกิดข้อผิดพลาด</td>
  </tr>
</tbody>
</table>  

<table>
<tbody>
<tr>
    <td>End Point</td>
    <td>"/create/createOne"</td>
  </tr>
  <tr>
    <td>Port</td>
    <td>3000</td>
  </tr>
  <tr>
    <td>Request</td>
    <td>GET</td>
  </tr>
  <tr>
    <td>Parameters</td>
    <td>{ fullName: <String>, age: <Integer>, telephone: <String>, address: <String> }</td>
  </tr>
  <tr>
    <td>Response</td>
    <td>JSON[Object]</td>
  </tr>
  <tr>
    <td rowspan="4">Status Message<br></td>
    <td>200 OK</td>
  </tr>
  <tr>
    <td>400 Bad Request: เกิดปัญหาเกิดขึเน</td>
  </tr>
  <tr>
    <td>500 Internal Server Error: หาก Server backend เกิดข้อผิดพลาด</td>
  </tr>
</tbody>
</table>  

***

> ### Database: MongoDB
  
### Menu Data Structure  
| Attributes | Datatype |
| ------------- | ------------- |
| ID | String (Auto generate) |
| fullName | String |
| age | Integer |
| telephone | String |
| address | String |
  
### Examples  

* Collection: DTAC   
* Attributes: 
  * ID: a62efc05-373e-4308-a834-1d8940803a6a
  * fullName: "Thanatorn"
  * age: 20
  * telephone: "0631131331"
  * address: "Ladkrabang"




