<!DOCTYPE html>
<html lang="uk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Моє портфоліо</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f2f2f2;
            margin: 0;
            padding: 20px;
        }

        .container {
            max-width: 850px;
            margin: auto;
            background: white;
            border: 2px solid #333;
            padding: 20px;
        }

        h1 {
            text-align: center;
        }

        header {
            border-bottom: 2px solid #333;
            padding: 10px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        nav a {
            text-decoration: none;
            color: black;
            border: 1px solid #555;
            padding: 10px 15px;
            margin: 3px;
            display: inline-block;
        }

        .main {
            display: flex;
            gap: 20px;
            margin-top: 30px;
            align-items: flex-start;
        }

        .photo {
            width: 180px;
            height: 180px;
            border: 2px solid #555;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .info {
            border: 2px solid #555;
            padding: 20px;
            flex: 1;
        }

        .quote {
            text-align: center;
            border: 2px solid #555;
            padding: 20px;
            margin: 20px auto;
            width: 50%;
        }

        .bottom {
            border: 2px solid #555;
            min-height: 130px;
            margin-top: 30px;
            padding: 15px;
        }
    </style>
</head>

<body>

<div class="container">

    <h1>Особисте портфоліо</h1>

    <header>
        <b>Portfolio</b>

        <nav>
            <a href="#">Головна</a>
            <a href="#">Про мене</a>
            <a href="#">Контакти</a>
        </nav>
    </header>

    <div class="main">

        <div class="photo">
            Фото
        </div>

        <div class="info">
            <h3>Прізвище, ім'я:</h3>
            <p>• Дата народження: 17/10</p>
            <p>• Місце навчання</p>
            <p>• Клас</p>
        </div>

    </div>

    <div class="quote">
        <h2>Цитата</h2>
        <p>Мій улюблений вислів</p>
    </div>

    <div class="bottom">
        <h3>Про мене</h3>
        <p>Тут можна розповісти про себе та свої захоплення.</p>
    </div>

</div>

</body>
</html>