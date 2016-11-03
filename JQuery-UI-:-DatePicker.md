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

