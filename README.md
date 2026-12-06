# PR-14-repository
<!DOCTYPE html>
<!-- saved from url=(0425)file:///C:/Users/%D0%9E%D0%BB%D0%B5%D0%BA%D1%81%D0%B0%D0%BD%D0%B4%D1%80/AppData/Local/Temp/c7dcfa6c-5fd3-439a-9fbb-0e3e6689be16_WEB_%D1%82%D0%B5%D1%85%D0%BD%D0%BE%D0%BB%D0%BE%D0%B3%D1%96%D1%97_%D0%9F%D1%80%D0%B0%D0%BA%D1%82%D0%B8%D1%87%D0%BD%D0%B0_%D1%80%D0%BE%D0%B1%D0%BE%D1%82%D0%B0_13_%D0%A4%D0%B5%D0%B4%D0%BE%D1%80%D0%BE%D0%B2_%D0%9E%D0%BB%D0%B5%D0%BA%D1%81%D0%B0%D0%BD%D0%B4%D1%80_%D0%9A%D0%9D24.zip.e16/PR13/index1.html -->
<html lang="uk"><head><meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
    
    <meta name="author" content="Федоров Олександр, КН-24">
    <title>Завдання 1 - Трансформація Гордієнко М КН-24</title>
    <style>
        body { font-family: Arial, sans-serif; padding: 20px; }
        h2 { color: #333; border-bottom: 2px solid #c0392b; padding-bottom: 5px; }
        h3 { margin-top: 30px; }
        .row { margin-bottom: 20px; }
        
        .btn {
            display: inline-block;
            background: linear-gradient(to bottom, #c0392b, #7b241c);
            color: white;
            padding: 15px 30px;
            margin: 10px;
            border: none;
            border-radius: 5px;
            font-size: 16px;
            cursor: pointer;
            box-shadow: 2px 2px 5px rgba(0,0,0,0.5);
            transition: transform 0.3s ease;
        }

        .scale-1:hover { transform: scale(1.2); }
        .scale-2:hover { transform: scale(0.8); }
        .scale-3:hover { transform: scaleX(1.5); }
        .scale-4:hover { transform: scaleY(1.5); }

        .trans-1:hover { transform: translate(20px, 0); }
        .trans-2:hover { transform: translate(-20px, 0); }
        .trans-3:hover { transform: translate(0, 20px); }
        .trans-4:hover { transform: translate(0, -20px); }

        .rot-1:hover { transform: rotate(45deg); }
        .rot-2:hover { transform: rotate(-45deg); }
        .rot-3:hover { transform: rotate(90deg); }
        .rot-4:hover { transform: rotate(180deg); }

        .skew-1:hover { transform: skew(10deg); }
        .skew-2:hover { transform: skew(-10deg); }
        .skew-3:hover { transform: skewX(20deg); }
        .skew-4:hover { transform: skewY(10deg); }

        .origin-1 { transform-origin: top left; }
        .origin-1:hover { transform: rotate(20deg); }
        .origin-2 { transform-origin: top right; }
        .origin-2:hover { transform: rotate(-20deg); }
        .origin-3 { transform-origin: bottom left; }
        .origin-3:hover { transform: rotate(20deg); }
        .origin-4 { transform-origin: bottom right; }
        .origin-4:hover { transform: rotate(-20deg); }
    </style>
</head>
<body>
    <h2>Практична робота №12. Завдання 1 - Трансформація</h2>
    <p><strong>Автор:</strong> Гордієнко М, група КН-24 | <strong>Дата:</strong> 16.11.2026</p>

    <h3>1. Scale - збільшує або зменшує елемент</h3>
    <div class="row">
        <button class="btn scale-1">Кнопка 1</button>
        <button class="btn scale-2">Кнопка 2</button>
        <button class="btn scale-3">Кнопка 3</button>
        <button class="btn scale-4">Кнопка 4</button>
    </div>

    <h3>2. Translate - зсуває елемент</h3>
    <div class="row">
        <button class="btn trans-1">Кнопка 1</button>
        <button class="btn trans-2">Кнопка 2</button>
        <button class="btn trans-3">Кнопка 3</button>
        <button class="btn trans-4">Кнопка 4</button>
    </div>

    <h3>3. Rotate - обертає елемент</h3>
    <div class="row">
        <button class="btn rot-1">Кнопка 1</button>
        <button class="btn rot-2">Кнопка 2</button>
        <button class="btn rot-3">Кнопка 3</button>
        <button class="btn rot-4">Кнопка 4</button>
    </div>

    <h3>4. Skew - деформує елемент</h3>
    <div class="row">
        <button class="btn skew-1">Кнопка 1</button>
        <button class="btn skew-2">Кнопка 2</button>
        <button class="btn skew-3">Кнопка 3</button>
        <button class="btn skew-4">Кнопка 4</button>
    </div>

    <h3>5. Transform-origin - зміна центру трансформації</h3>
    <div class="row">
        <button class="btn origin-1">Кнопка 1</button>
        <button class="btn origin-2">Кнопка 2</button>
        <button class="btn origin-3">Кнопка 3</button>
        <button class="btn origin-4">Кнопка 4</button>
    </div>

</body></html>
