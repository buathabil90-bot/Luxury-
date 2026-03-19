<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>It's My Birthday!</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background: linear-gradient(135deg, #fce4ec 0%, #f8bbd0 100%);
            color: #880e4f;
            text-align: center;
        }
        .container {
            background: white;
            padding: 2rem;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            max-width: 400px;
        }
        h1 { margin-bottom: 0.5rem; }
        .cake { font-size: 50px; margin: 20px 0; }
        .btn {
            background-color: #ec407a;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            text-decoration: none;
            font-weight: bold;
            transition: 0.3s;
        }
        .btn:hover { background-color: #d81b60; }
    </style>
</head>
<body>

<div class="container">
    <div class="cake">🎂</div>
    <h1>Happy Birthday to Me!</h1>
    <p>Terima kasih sudah mampir! Hari ini aku merayakan satu tahun lagi perjalanan hidup yang luar biasa.</p>
    <p><i>"Stay happy, stay humble."</i></p>
    <br>
    <button class="btn" onclick="celebrate()">Klik Untuk Kejutan!</button>
</div>

<script>
    function celebrate() {
        alert("Yay! Terima kasih atas doa-doanya! 🎉✨");
        document.body.style.backgroundColor = "#f06292";
    }
</script>

</body>
</html>
