#JQuery UI : DatePicker

*sample code*
```HTML
<html>
    <head>
        <title>JQuery Library</title>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">       
 
        <!-- import file -->
        <link rel="stylesheet" href="file/jquery-ui-1.9.2.custom.css">
        <script type="text/javascript" src="file/jquery-1.8.3.js"></script>
        <script type="text/javascript" src="file/jquery-ui-1.9.2.custom.js"></script>
        
        <!-- coding -->
        <script>
            $(function() {
                $(":text").datepicker({
                    dateFormat:'dd/mm/yy', 
                    showButtonPanel:true,
                    showAnim:'show', 
                    changeMonth:true, 
                    changeYear:true
                });
            });     
        </script>
        
    </head>
    <body>
        <div>JQuery UI : DatePicker</div>
        
        <!-- test -->
        <input type="text" value=""> 
        
    </body>
</html>
```

### วิธีการติดตั้ง

**ขั้นตอนที่ 1 : Download**

1. Download file ได้ที่ http://jqueryui.com/download/

2. เลือก Version เป็น 1.9.2

<img src="https://www.img.in.th/images/257e6c565487ee9f64e092e028d413dc.png" border="0">

3. สามารถเลือก Theme ที่ชอบได้

<img src="https://www.img.in.th/images/5db791751f31de6fa184889fb8e848a9.png" border="0">

4. จากนั้นกด download ซึ่ง file ที่ได้จะเป็น file .zip

**ขั้นตอนที่ 2 : Extract file**

1. จะมี files ที่สำคัญอยู่ 3 ส่วน คือ

<img src="https://www.img.in.th/images/824c25bed26cd985b79a27a63ab5addd.png" border="0">

jquery-ui-1.9.2.custom.css

jquery-1.8.3.js และ jquery-ui-1.9.2.custom.js

**ขั้นตอนที่ 3 : Import file**

       - นำ files ทั้ง 3 ไว้ใน folder เดียวกัน (ตัวอย่าง file)

```HTML
   <head>
       <!-- import file -->
       <link rel="stylesheet" href="file/jquery-ui-1.9.2.custom.css">
       <script type="text/javascript" src="file/jquery-1.8.3.js"></script>
       <script type="text/javascript" src="file/jquery-ui-1.9.2.custom.js"></script>
   </head>
```

<img src="https://www.img.in.th/images/9165cc60ccf5d0f8b185dbf6e8a8b005.png" border="0">

**ขั้นตอนที่ 4 : Coding**

```HTML
   <head>
<script>
       		            <!-- coding -->
            $(function() {
                $(":text").datepicker({
                    dateFormat:'dd/mm/yy', 
                    showButtonPanel:true,
                    showAnim:'show', 
                    changeMonth:true, 
                    changeYear:true
                });
            });     
  </script>
	 </head>

<body>        
        <!-- test -->
        <input type="text" value=""> 
</body>
```
**ตัวอย่างการใช้งานเบื้องต้น**

<img src="https://www.img.in.th/images/0a900ea5a61692f6cace3224f1a7b949.png" border="0">

1. คลิกที่ text field ด้านล่าง จะแสดงปฏิทินขึ้นมา

<img src="https://www.img.in.th/images/da258bee1d4776450f141608b8983656.png" border="0">

2. เลือกวันที่ หรือเลือกเดือน และปี จาก drop box ได้

<img src="https://www.img.in.th/images/bc09b11f324eab86542a54efc0ecc58a.png" border="0">

**หน้าจอการแสดงผลลัพธ์**

<img src="https://www.img.in.th/images/0551d4ba25519cce3918391049c10c65.png" border="0">

**sample code**

```HTML
  <html>
    <head>
        <title>JQuery Library</title>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">       
 
        <!-- import file -->
        <link rel="stylesheet" href="file/jquery-ui-1.9.2.custom.css">
        <script type="text/javascript" src="file/jquery-1.8.3.js"></script>
        <script type="text/javascript" src="file/jquery-ui-1.9.2.custom.js"></script>
        
        <!-- coding -->
        <script>
            $(function() {
                $(":text").datepicker({
                    dateFormat:'dd/mm/yy', 
                    showButtonPanel:true,
                    showAnim:'show', 
                    changeMonth:true, 
                    changeYear:true
                });
            });     
        </script>
        
    </head>
    <body>
        <div>JQuery UI : DatePicker</div>
        
        <!-- test -->
        <input type="text" value=""> 
        
    </body>
</html>

```







