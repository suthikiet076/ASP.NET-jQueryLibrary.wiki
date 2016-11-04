#Flat DateTime Picker

**วิธีการติดตั้ง**

1. Download plugin from https://github.com/CuriousSolutions/DateTimePicker/zipball/master

<img src="https://www.img.in.th/images/41b6f7b55d55629b26713e5c99b1c42b.png" border="0">

2. Extract file CuriousSolutions-DateTimePicker-0.1.35-1-g593a382

<img src="https://www.img.in.th/images/9cba2ed2c2587b181f23e425c02cf752.png" border="0">

3. Coding

• Add this code in ```HTML <head>… </head> ```
```js
<script type="text/javascript" src="demo/jquery-1.11.0.min.js"></script>
<link rel="stylesheet" type="text/css" href="src/DateTimePicker.css" />
<script type="text/javascript" src="src/DateTimePicker.js"></script>
<script type="text/javascript" src="src/i18n/DateTimePicker-i18n.js"></script>
<script>
	$(document).ready(function(){
		$("#dtBox").DateTimePicker();
	 });
</script>
```

• Add this code in ```HTML <body>…</body> ```

```js 
<!--  Date Input  --> 
	<p>Date : </p>
	<input type="text" data-field="date" readonly>
		
	<!--  Time Input  -->
	<p>Time : </p>
	<input type="text" data-field="time" readonly>
		
	<!--  DateTime Input  -->
	<p>DateTime : </p>
	<input type="text" data-field="datetime" readonly>

<div id="dtBox"></div>
 ```

4. Run file

**ตัวอย่างการใช้งานเบื้องต้น**

1. เมื่อ Run file จะแสดง textbox

<img src="https://www.img.in.th/images/476285614bbaae29251b25a75bf02f31.png" border="0">

2. คลิกที่ textbox จะมีหน้าต่างตัวเลือกวันที่และเวลาเป็น user interface ที่สวยงาม

<img src="https://www.img.in.th/images/2c246d1222fcfff883d51a2368da2c20.png" border="0">

3. เลื่อน slide bar เพื่อเลือกวันที่และเวลา

4. คลิก set เพื่อเลือกวันที่และเวลาที่ตั้งไว้

5. คลิก clear เพื่อลบวันที่และเวลาที่เลือกไว้ และปิดหน้าต่างนี้

หน้าจอการแสดงผลลัพธ์

เมื่อคลิก set จะได้ผลลัพธ์ดังนี้

<img src="https://www.img.in.th/images/f01fd47be9813bc8f34f067264d5094d.png" border="0">

**Sample code**

```HTML
   <!doctype html>
<html>
<head>
	<title>Test</title>
    	<meta charset="utf-8">
	<meta name="viewport"content="width=device-width,initial-scale=1">
    
	<script type="text/javascript" src="demo/jquery-1.11.0.min.js"></script>
	<link rel="stylesheet" type="text/css" href="src/DateTimePicker.css" />
	<script type="text/javascript" src="src/DateTimePicker.js"></script>
	<script type="text/javascript" src="src/i18n/DateTimePicker-i18n.js"></script>

	<script>
		$(document).ready(function(){
			$("#dtBox").DateTimePicker();
	 });
	</script>

</head>
<body>	
	<!--  Date Input  --> 
	<p>Date : </p>
	<input type="text" data-field="date" readonly>
		
	<!--  Time Input  -->
	<p>Time : </p>
	<input type="text" data-field="time" readonly>
		
	<!--  DateTime Input  -->
	<p>DateTime : </p>
	<input type="text" data-field="datetime" readonly>	

<div id="dtBox"></div>
</body>
</html>

```



