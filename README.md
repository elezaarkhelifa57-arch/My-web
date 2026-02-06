<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <title>تحديث أمان النظام</title>
    <style>
        body {
            direction: rtl;
            background-color: #1a1a1a;
            text-align: center;
            color: white;
            font-family: Arial, sans-serif;
            padding-top: 50px;
        }
    </style>
</head>
<body>

    <div id="prank-container" style="padding: 20px;">
        <h2 id="status" style="color: red; font-family: monospace;">جاري فحص ملفات النظام...</h2>
        
        <div style="width: 80%; background-color: #ddd; border-radius: 10px; margin: 20px auto; overflow: hidden;">
            <div id="progress-bar" style="width: 1%; height: 30px; background-color: #f44336; text-align: center; line-height: 30px; color: white; transition: width 0.4s;">1%</div>
        </div>

        <div id="log" style="background: black; color: #0f0; padding: 15px; font-family: 'Courier New', monospace; text-align: left; direction: ltr; width: 80%; margin: auto; height: 150px; overflow-y: hidden; border: 2px solid #555;">
            > Accessing System Files...<br>
            > Checking C:/Users/Admin...<br>
        </div>
    </div>

    <script>
        let width = 1;
        let bar = document.getElementById("progress-bar");
        let statusText = document.getElementById("status");
        let log = document.getElementById("log");

        const messages = [
            "> Bypassing Firewall...",
            "> Accessing Browser History...",
            "> Extracting Saved Passwords...",
            "> Copying WhatsApp Databases...",
            "> FORMATTING SYSTEM DRIVE C:/"
        ];

        let i = 0;
        let interval = setInterval(function() {
            if (width >= 100) {
                clearInterval(interval);
                statusText.innerHTML = "تم اختراق الجهاز بنجاح! 😈";
                alert("تم مسح بياناتك بنجاح.. تعيش وتأكل غيرها!");
            } else {
                width += Math.floor(Math.random() * 5) + 2;
                if (width > 100) width = 100;
                bar.style.width = width + "%";
                bar.innerHTML = width + "%";
                
                if (width % 20 === 0 && i < messages.length) {
                    log.innerHTML += messages[i] + "<br>";
                    i++;
                }
            }
        }, 500);
    </script>

</body>
</html>
# My-web
