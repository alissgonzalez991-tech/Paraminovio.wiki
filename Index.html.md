
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Para Mi Amor 💖</title>
    <style>
        /* Fuentes y colores */
        @import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap');

        body {
            margin: 0;
            font-family: 'Roboto', sans-serif;
            background: linear-gradient(to bottom right, #ffe6f0, #ffd6e8);
            color: #333;
            text-align: center;
        }

        header {
            background-color: #ff99c8;
            padding: 50px 20px;
            color: white;
        }

        header h1 {
            font-size: 3rem;
            margin: 0;
        }

        header p {
            font-size: 1.2rem;
            margin-top: 10px;
        }

        main {
            padding: 40px 20px;
            max-width: 800px;
            margin: auto;
        }

        .message {
            background-color: #fff0f5;
            padding: 20px;
            border-radius: 15px;
            margin-bottom: 30px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
            font-size: 1.1rem;
            line-height: 1.6;
        }

        .heart {
            color: #ff0066;
            font-size: 2rem;
            animation: pulse 1.5s infinite;
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.3); }
            100% { transform: scale(1); }
        }

        footer {
            padding: 30px 20px;
            background-color: #ff99c8;
            color: white;
            font-size: 1rem;
        }

        button {
            background-color: #ff4da6;
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 25px;
            font-size: 1rem;
            cursor: pointer;
            margin-top: 20px;
            transition: 0.3s;
        }

        button:hover {
            background-color: #ff1a75;
        }
    </style>
</head>
<body>
    <header>
        <h1>Para Mi Amor 💖</h1>
        <p>Un espacio lleno de recuerdos y cariño para ti, [nombre de tu novio]</p>
    </header>

    <main>
        <div class="message">
            <p>Mi amor <span class="heart">❤️</span>,</p>
            <p>Quiero que sepas que te amo con todo mi corazón. Aunque hemos pasado momentos difíciles, nada puede borrar lo que siento por ti. Cada día contigo es un regalo y un motivo para sonreír 💞.</p>
            <p>Gracias por volver, por quedarte, y por darme otra oportunidad. Siempre te elijo, y siempre te amaré, sin importar nada 💫.</p>
            <p>Te amo más de lo que las palabras pueden decir ❤️</p>
        </div>

        <div class="message">
            <p>Recuerdos de nosotros:</p>
            <ul>
                <li>Primer paseo juntos 🌸</li>
                <li>Tu abrazo que me hace sentir en casa 🤗</li>
                <li>Las risas hasta que nos dolía la panza 😂</li>
                <li>Todos los mensajes y notas que nos hemos enviado 💌</li>
            </ul>
        </div>

        <button onclick="showSurprise()">Haz clic para una sorpresa 💖</button>

        <div id="surprise" class="message" style="display:none; margin-top:20px;">
            <p>🎶 “Cada momento contigo es mi canción favorita…” 🎶</p>
            <p>Te amo, mi vida. Siempre serás mi persona favorita 💞</p>
        </div>
    </main>

    <footer>
        Creado con amor por [Tu Nombre] 💖
    </footer>

    <script>
        function showSurprise() {
            document.getElementById('surprise').style.display = 'block';
        }
    </script>
</body>
</html>