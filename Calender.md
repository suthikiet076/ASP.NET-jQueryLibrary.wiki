#Calender

**วิธีการติดตั้ง**

เพิ่ม tag สำหรับ การแสดงผลของ Calendar ในการ Pickup

```HTML
   <a class="c-btn c-datepicker-btn">
    <span class="material-icon">calender</span>
  </a>
```

เพิ่ม tag สำหรับ การ Output ในการแสดงผลลัพธ์ให้แสดงค่าจาก Calendar
```HTML
<pre id="output"></pre>
```

สุดท้ายเพิ่มการ Require ไฟล์ Script ของ Calendar และเพิ่มในส่วนของการเรียกใช้งาน ปิด-เปิด Calendar
```HTML
<script src="[Your Path]/datepicker.standalone.js" charset="utf-8"></script>
  <script>
    const picker = new MaterialDatePicker({})
      .on('submit', (d) => {
        output.innerText = d;
      });

    const el = document.querySelector('.c-datepicker-btn');
    el.addEventListener('click', () => {
      picker.open();
    }, false);
</script>
```
**ตัวอย่างการใช้งานเบื้องต้น**

<img src="https://www.img.in.th/images/1f3b0158003930ef97f61c5a51745e7b.png" border="0">

1. กดคลิ๊กปุ่ม Calender
 
2. เลือกวันที่

<img src="https://www.img.in.th/images/8d636c9bc471e3ab9c3486e7be375b19.png" border="0">

3. เลือกเวลาสามารถเลือกหน่วยว่าเป็น AM หรือ PM ได้ เมื่อเสร็จสิ้นกด OK หากจะยกเลิกกด Cancel

<img src="https://www.img.in.th/images/6b591e21de84b1766c122311542112cb.png" border="0">

**ผลลัพธ์**

<img src="https://www.img.in.th/images/531d23014ef14ca534b8a1429edfa779.png" border="0">

**Sample Code**

<a href="https://www.img.in.th/image/9UAe"><img src="https://www.img.in.th/images/96f44c41e275ea8231e7992b5420dd2c.png" border="0"></a>

ตัวอย่าง Function ของการ Input ค่าของวัน เดือน



  
