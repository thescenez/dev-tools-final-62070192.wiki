# Planing & Design

* [**User Flow**](#User-Flow)
* [**Acceptance Test**](#Acceptance-Test)
* [**Technical**](#Technical)
* [**Testing strategies**](#Testing-strategies)
* [**Commit message**](#Commit-message)
* [**Project management tools**](#Project-management-tools)

# User Flow
<div align='center'><img src='https://github.com/thescenez/dev-tools-final-62070192/blob/main/wiki/userflow.png' width='100%'></img></div><br>

1. ผู้ใช้งานจะเริ่มต้นที่หน้า `Home Page`
2. จากนั้นผู้ใช้งานกดปุ่ม register เพื่อทำการเข้าไปยัง `Reserve Vaccine Page`
3. ผู้ใช้งานทำการกรอกข้อมูลลงในฟอร์ม เช่น ชื่อ-นามสกุล วันเดือนปีเกิด เลขบัตรประชาชน เป็นต้น
4. หลังจากนั้นผู้ใช้งานกด Next เพื่อไปยังหน้า `Reserve Summary Page`
5. ผู้ใช้ทำการตรวจสอบข้อมูลและกดปุ่ม Confirm เพื่อทำการยืนยันการลงทะเบียนวัคซีน

# Acceptance Test
> [**https://docs.google.com/spreadsheets/d/1yxzZs1Zi_FCUCY21KnT5fhd9ZWUJEiEEhD9A1gYctsM/edit#gid=0**](https://docs.google.com/spreadsheets/d/1yxzZs1Zi_FCUCY21KnT5fhd9ZWUJEiEEhD9A1gYctsM/edit#gid=0)

# Technical
<div align='center'><img src='https://github.com/thescenez/dev-tools-final-62070192/blob/main/wiki/technical.png' width='50%'></img></div><br>

### Frontend
* UI Design
* Coding - Vue.js
* Testing - Unit testing & Component testing
* Deployment - Docker

### Backend
* Develop - Express.js
* Testing - Unit testing & Component testing
* Deployment - Docker

### Database
* MySQL
> ใช้เป็น RDS ของ AWS เพื่อทำการสร้างดาต้าเบสไว้บน Cloud โดยมีตาราง ดังนี้
* user (ผู้ใช้ที่ทำการลงทะเบียนวัคซีน)
* location (สถานที่รับวัคซีน)

# Testing strategies
## Tools ที่ใช้
<table>
<tr align='center'>
<th>
</th>
<th>Frontend</th>
<th>Backend</th>
</tr>
<tr align='center'>
<th>Unit test</th>
<td>Jest</td>
<td>Jest</td>
</tr>
<tr align='center'>
<th>Component test
</th>
<td>Jest</td>
<td>Jest</td>
</tr>
<tr align='center'>
<th>End-to-end test</th>
<td>Cypress</td>
<td>Cypress</td>
</tr>
</table>

### Unit test
> ใช้ Jest ในการทดสอบ
* ทุกส่วนต้องเป็นอิสระต่อกัน
* ทดสอบส่วนเล็ก ๆ ว่าสามารถทำงานได้ไหม
* ถ้ามีการเชื่อมต่อกับส่วนอื่นทำการ mockup ขึ้นมา
* ทำ test ในส่วน business logic ด้วย

### Component test
> ใช้ Jest ในการทดสอบ
* ในส่วนของ frontend component test จะทำการ mockup api ขึ้นมา เพื่อทำการทดสอบ
* ในส่วนของ backend component test จะทำการ mockup database ขึ้นมาเพื่อทำการทดสอบ
* ไม่มีการยุ่งกับ external service

### End-to-End test
> ใช้ Cypress ในการทดสอบ
* ทดสอบการทำงานตลอดทั้ง flow ใช้การยิง api จริงและต่อ database จริง

# Commit message
### รูปแบบของ commit messages:
```
<type>: <description>
```

### Types of commit messages:
<table>
<tr>
<th>Types</th>
<th>Description</th>
</tr>
<tr>
<td>build</td>
<td>การเปลี่ยนแปลงที่มีผลกระทบเกี่ยวกับ build system หรือ external dependencies เช่น scopes: gulp, broccoli, npm</td>
</tr>
<tr>
<td>ci</td>
<td>การเปลี่ยนแปลงที่เกี่ยวกับ CI configuration files หรือ scripts เช่น scopes: Travis, Circle, BrowserStack, SauceLabs</td>
</tr>
<tr>
<td>docs</td>
<td>การเปลี่ยนแปลงที่เกี่ยวกับเอกสาร (documentation)</td>
</tr>
<tr>
<td>feat</td>
<td>การเพิ่มฟีเจอร์ใหม่ของซอฟต์แวร์</td>
</tr>
<tr>
<td>fix</td>
<td>การแก้ไขบัคต่าง ๆ</td>
</tr>
<tr>
<td>perf</td>
<td>การเปลี่ยนแปลงโค้ดที่เพิ่มประสิทธิภาพการทำงานของซอฟต์แวร์</td>
</tr>
<tr>
<td>refactor</td>
<td>การเปลี่ยนแปลงที่เกี่ยวกับ refactoring code</td>
</tr>
<tr>
<td>style</td>
<td>การเปลี่ยนแปลงที่ไม่เกี่ยวข้องกับการทำงานของโค้ด เช่น white-space, formatting, missing semi-colons, etc</td>
</tr>
<tr>
<td>test</td>
<td>การเพิ่ม tests หรือแก้ไข tests ที่มีอยู่</td>
</tr>
<tr>
<td>add</td>
<td>การเพิ่มในส่วนโค้ดของซอฟต์แวร์ หรือการเพิ่มข้อมูลเนื้อหาภายใน wiki</td>
</tr>
<tr>
<td>edit</td>
<td>การแก้ไขในส่วนโค้ดของซอฟต์แวร์ หรือการเพิ่มข้อมูลเนื้อหาภายใน wiki</td>
</tr>

<tr>
<td>wiki</td>
<td>การเพิ่มหรือการเปลี่ยนแปลงข้อมูลภายใน wiki เท่านั้น</td>
</tr>
</table>

### Description:
```
- คำอธิบายเกี่ยวกับการ commit นั้น ๆ ที่อ่านแล้วสามารถเข้าใจว่า commit นั้นคืออะไร เกี่ยวกับอะไร
- ใช้เป็นภาษาอังกฤษ
- ความยาวไม่เกิน 75 ตัวอักษร
```

# Project management tools
> [**Task in ASANA**](https://app.asana.com/0/1202251904866366/board)
