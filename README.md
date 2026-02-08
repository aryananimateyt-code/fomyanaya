
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rose Day Wishes for AneBelle 💖</title>
    <style>
        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #ff9a9e, #fecfef, #ffecd2);
            color: #333;
            text-align: center;
            margin: 0;
            padding: 0;
            overflow: hidden; /* Prevent scrollbars from floating elements */
            position: relative;
        }
        .container {
            max-width: 800px;
            margin: 50px auto;
            padding: 20px;
            background: rgba(255, 255, 255, 0.8);
            border-radius: 15px;
            box-shadow: 0 0 20px rgba(0, 0, 0, 0.1);
        }
        h1 {
            font-size: 3em;
            color: #e91e63;
            margin-bottom: 20px;
        }
        p {
            font-size: 1.5em;
            line-height: 1.6;
            margin: 20px 0;
        }
        .flirt {
            font-style: italic;
            color: #ff5722;
        }
        .emojis {
            font-size: 2em;
            margin: 20px 0;
        }
        /* Floating animations */
        .floating {
            position: absolute;
            font-size: 2em;
            animation: float 10s linear infinite;
            pointer-events: none;
        }
        @keyframes float {
            0% { bottom: -10%; opacity: 1; }
            100% { bottom: 110%; opacity: 0; }
        }
        .heart { color: #e91e63; }
        .rose { color: #ff5722; }
    </style>
</head>
<body>
    <div class="container">
        <h1>Happy Rose Day, My Cute AneBelle! 🌹💖</h1>
        <p>Hey there, my adorable bestie AneBelle! 😘 On this special Rose Day, I just wanted to say how incredibly cute you are – like a fluffy kitten with a heart of gold. 🐱💕 You're the one who makes my days brighter, and I can't help but flirt a little: if you were a rose, you'd be the most enchanting one in the garden, blooming just for me. 🌸😉</p>
        <p class="flirt">Wanna know a secret? Every time I see you, my heart does a little dance. 💃❤️ Let's make this Rose Day unforgettable – you're my favorite bloom! 🌹😍</p>
        <div class="emojis">🐱💖🌹😻💕🌸😘🐾</div>
    </div>

    <!-- Floating elements -->
    <div id="floating-container"></div>

    <script>
        const container = document.getElementById('floating-container');
        const emojis = ['💖', '🌹', '🐱', '💕', '🌸', '😻'];

        function createFloatingEmoji() {
            const emoji = document.createElement('div');
            emoji.className = 'floating';
            emoji.textContent = emojis[Math.floor(Math.random() * emojis.length)];
            emoji.style.left = Math.random() * 100 + '%';
            emoji.style.animationDelay = Math.random() * 5 + 's';
            container.appendChild(emoji);

            // Remove after animation
            setTimeout(() => {
                container.removeChild(emoji);
            }, 10000);
        }

        // Create floating emojis every 2 seconds
        setInterval(createFloatingEmoji, 2000);
    </script>
</body>
</html># fomyanaya
