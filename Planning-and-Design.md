# Planning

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

## Acceptance Test
| Case No | Case Name | Case Decription | Input | Expected Result | Test Result |
| :-----------: | :-----------: | :-----------: | :-----------: | :-----------: | :-----------: |
| 1 | สุ่มอาหารทั้งหมด | สุ่มอาหารโดยไม่กำหนดเงื่อนไขใดๆ | { tag1: *, tag 2: *, tag3: *} | { randomList: [ {id: 1}, {id: 3}, {id: 6} ] } | แสดงรายการเมนูสุ่มจำนวนไม่เกิน 3 เมนู |
| 2 | สุ่มอาหารเมนูข้าว | สุ่มอาหารโดยกำหนดประเภทเป็นข้าว ไม่ระบุวิธีการปรุง และไม่กำหนดวัตถุดิบหลัก | { tag1: ข้าว, tag 2: *, tag3: *} | { randomList: [ {id: 1}, {id: 5}, {id: 6} ] } | แสดงรายการเมนูสุ่มจำนวนไม่เกิน 3 เมนู |
| 3 | สุ่มอาหารเมนูข้าวกับผัด | สุ่มอาหารโดยกำหนดประเภทเป็นเส้น กำหนดวิธีปรุงเป็นผัด และกำหนดวัตถุดิบหลักเป็นหมู | { tag1: ข้าว, tag 2: ผัด, tag3: *} | { randomList: [ {id: 1}, {id: 5}] } | แสดงรายการเมนูสุ่มจำนวนไม่เกิน 3 เมนู |
| 4 | สุ่มอาหารเมนูเส้นกับหมู | สุ่มอาหารโดยกำหนดประเภทเป็นเส้น ไม่ระบุวิธีการปรุง และกำหนดวัตถุดิบหลักเป็นหมู | { tag1: เส้น, tag2: *, tag3: หมู} | { randomList: [ {id: 2}, {id: 3} ] } | แสดงรายการเมนูสุ่มจำนวนไม่เกิน 3 เมนู |
| 5 | สุ่มอาหารเมนูเส้นกับก๋วยเตี๋ยวและหมู | สุ่มอาหารโดยกำหนดประเภทเป็นเส้น กำหนดประเภทของเส้นเป็นก๋วยเตี๋ยว และกำหนดวัตถุดิบหลักเป็นหมู | { tag1: เส้น, tag2: ก๋วยเตี๋ยว, tag3: หมู} | { randomList: [ {id: 2} ] } | แสดงรายการเมนูสุ่มจำนวนไม่เกิน 3 เมนู |
| 6 | สุ่มอาหารเมนูเส้นกับขนมจีนและไก่ | สุ่มอาหารโดยกำหนดประเภทเป็นเส้น กำหนดประเภทของเส้นเป็นขนมจีน และกำหนดวัตถุดิบหลักเป็นไก่ | { tag1: เส้น, tag2: ขนมจีน, tag3: ไก่} | { error: {status: 404, err: "Not Found"} } | แสดงข้อความว่า "ไม่มีผลลัพธ์" |

**Data Sample for Acceptance Test**
| id | name | tag 1 | tag 2 | tag 3 |
| :-----------: | :-----------: | :-----------: | :-----------: | :-----------: |
| 1 | ข้าวผัดกะเพราไก่ | ข้าว | ผัด | ไก่ |
| 2 | เส้นเล็กหมูน้ำตก | เส้น | ก๋วยเตี๋ยว(ไทย) | หมู |
| 3 | ราเมงหมูมิโซะ | เส้น | ราเมงและอูด้ง | หมู |
| 4 | สปาเก็ตตี้กุ้ง | เส้น | พาสต้า | กุ้ง |
| 5 | ข้าวผัดหมูกรอบ | ข้าว | ผัด | หมู |
| 6 | ข้าวแกงกะหรี่ไก่ | ข้าว | แกง | ไก่ |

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
    <td>"/randomMenu"</td>
  </tr>
  <tr>
    <td>Port</td>
    <td>9494</td>
  </tr>
  <tr>
    <td>Request</td>
    <td>GET</td>
  </tr>
  <tr>
    <td>Parameters</td>
    <td>Filters ที่รับเข้ามา</td>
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
    <td>400 Bad Request: หากไม่ได้รับ Parameter ที่ถูกต้อง</td>
  </tr>
  <tr>
    <td>404 Not Found: หากไม่มีผลลัพธ์การค้นหา</td>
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
| name | String |
| description| String |
| recipe | Object |
| tags | Array[String] |
  
### Examples  

* Collection: Menu   
* Attributes: 
  * ID: a62efc05-373e-4308-a834-1d8940803a6a
  * name: "ข้าวผัดหมู"
  * description: "ข้าวที่นำไปผัดกับหมูใส่ซอสปรุงรสและเครื่องเขียง"
  * recipe: {  
      "Steps": ["เตรียมวัสถุดิบ", "นำข้าวลงไปผัด", "ใส่น้ำตาล และ น้ำปลา 2 ช้อนโต๊ะ", "ใส่หมู", ...]  
      "Ingredient": Array [{
      "item": "หมู", 
      "value": 500g
      },{
      "item": "ข้าว"
      "value": 100g
      }]    
    }
* tags: ["ข้าว", "หมู", "ผัด", ...]



