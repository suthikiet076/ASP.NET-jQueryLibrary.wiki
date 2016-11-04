#jQuery SimpleEvent Calendar

**การติดตั้ง**
- เรียกใช้งาน jquery script
```HTML
   <script src="path of jquery"></script>
```
- เรียกใช้งาน calendar script
```HTML
   <script src="path of simplecalendar file js"></script> 
```
- เพิ่ม evironment ในการแสดงผลลัพธ์ Calendar ใน body

```HTML
 <div class="calendar hidden-print">
        <header>
             <h2 class="month"></h2>
             <a class="btn-prev fontawesome-angle-left" href="#"></a>
             <a class="btn-next fontawesome-angle-right" href="#"></a>
        </header>
        <table>
            <thead class="event-days">
                <tr></tr>
            </thead>
        <tbody class="event-calendar">
               <tr class="1"></tr>
               <tr class="2"></tr>
               <tr class="3"></tr>
               <tr class="4"></tr>
               <tr class="5"></tr>
               </tbody>
         </table>
     <div class="list">
  </div>
</div>
```
**การใช้งานเบื้องต้น**

jQuery.Simple-Event-Calendar สามารถเพิ่มกิจกกรรมที่จะทำลงในปฏิทินได้ โดยการเพิ่มข้อมูลกิจกรรมในแต่ละวันในไฟล์ data/events.json

<img src="https://www.img.in.th/images/9a357c698ade89e79f21818b4977231e.png" border="0">

แต่ละ Event จะประกอบด้วย
- เดือนของกิจกรรม
- วันของกิจกรรม
- ปีของกิจกรรม
- หัวข้อของกิจกรรม
- รายละเอียดของกิจกรรม

<img src="https://www.img.in.th/images/215e1c02ea2e3a42c75f426e522151e1.png" border="0">
