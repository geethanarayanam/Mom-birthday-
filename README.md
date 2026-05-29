<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday Amma!</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #fff5f5;
            overflow: hidden;
            height: 100vh;
            width: 100vw;
        }

        .page {
            position: absolute;
            top: 0;
            left: 0;
            width: 100vw;
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.8s ease-in-out;
        }

        .page.active {
            opacity: 1;
            pointer-events: auto;
        }

        /* --- PAGE 1: BEIGE CURTAINS --- */
        #page1 {
            background-color: #f3e6d7;
            z-index: 10;
        }

        .curtain-container {
            position: absolute;
            width: 100%;
            height: 100%;
            display: flex;
            z-index: 5;
            overflow: hidden;
        }

        .curtain {
            width: 50%;
            height: 100%;
            background: linear-gradient(90deg, #e6d5c3 0%, #f5ebd3 50%, #e6d5c3 100%);
            background-size: 60px 100%; /* Creates the folded curtain texture look */
            transition: transform 1.8s cubic-bezier(0.25, 1, 0.5, 1);
        }

        .curtain.left {
            transform-origin: left center;
            border-right: 1px solid #d4c0ab;
        }

        .curtain.right {
            transform-origin: right center;
            border-left: 1px solid #d4c0ab;
        }

        /* Open state: moves curtains from the middle to the ends */
        .curtains-open .curtain.left {
            transform: scaleX(0);
        }

        .curtains-open .curtain.right {
            transform: scaleX(0);
        }

        /* Small Round Brown Button placed perfectly in the center */
        .curtain-button {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 35px;
            height: 35px;
            background-color: #5c4033; /* Brown button */
            border: 3px solid #3d2b22;
            border-radius: 50%;
            cursor: pointer;
            z-index: 6;
            box-shadow: 0 4px 8px rgba(0,0,0,0.4);
            transition: transform 0.3s, opacity 0.6s;
        }

        .curtain-button:hover {
            transform: translate(-50%, -50%) scale(1.15);
        }

        .curtains-open .curtain-button {
            opacity: 0;
            pointer-events: none;
        }

        .welcome-text {
            text-align: center;
            color: #7a431d;
            padding: 20px;
        }

        .welcome-text h1 {
            font-size: 3rem;
            margin-bottom: 15px;
            text-shadow: 1px 1px 2px rgba(0,0,0,0.1);
        }

        .next-btn {
            margin-top: 25px;
            padding: 12px 35px;
            background-color: #b85c2c;
            color: white;
            border: none;
            border-radius: 25px;
            font-size: 1.1rem;
            cursor: pointer;
            box-shadow: 0 4px 10px rgba(0,0,0,0.15);
            transition: background 0.2s;
        }

        .next-btn:hover {
            background-color: #9c4b20;
        }

        /* --- PAGE 2: REVOLVING GIFT BOX & CAKES --- */
        #page2 {
            background: radial-gradient(circle, #fffdfa 0%, #fceade 100%);
        }

        .gift-container {
            perspective: 1000px;
            width: 180px;
            height: 180px;
            cursor: pointer;
            position: relative;
            margin-top: 20px;
        }

        .gift-box {
            width: 100%;
            height: 100%;
            position: absolute;
            transform-style: preserve-3d;
            animation: spinBox 5s infinite linear;
            transition: transform 0.5s ease-out;
        }

        /* 3D Gift Box Faces */
        .gift-face {
            position: absolute;
            width: 180px;
            height: 180px;
            background: #e74c3c;
            border: 2px solid #c0392b;
        }

        /* Gold Ribbons across faces */
        .gift-face::before {
            content: '';
            position: absolute;
            left: 50%;
            transform: translateX(-50%);
            width: 30px;
            height: 100%;
            background: #f1c40f;
        }
        .gift-face::after {
            content: '';
            position: absolute;
            top: 50%;
            transform: translateY(-50%);
            width: 100%;
            height: 30px;
            background: #f1c40f;
        }

        .face-front  { transform: rotateY(0deg) translateZ(90px); }
        .face-back   { transform: rotateY(180deg) translateZ(90px); }
        .face-left   { transform: rotateY(-90deg) translateZ(90px); }
        .face-right  { transform: rotateY(90deg) translateZ(90px); }
        .face-top    { transform: rotateX(90deg) translateZ(90px); background: #f05243; }
        .face-bottom { transform: rotateX(-90deg) translateZ(90px); }

        @keyframes spinBox {
            0% { transform: rotateX(-20deg) rotateY(0deg); }
            100% { transform: rotateX(-20deg) rotateY(360deg); }
        }

        /* Flying Cake Particles */
        .cake-particle {
            position: absolute;
            font-size: 3.5rem;
            pointer-events: none;
            opacity: 0;
            transition: transform 2s cubic-bezier(0.1, 0.8, 0.25, 1), opacity 1.8s ease-out;
            z-index: 100;
        }

        /* --- PAGE 3: TEMPLE & BELL --- */
        #page3 {
            background: linear-gradient(to bottom, #fff3e0 0%, #ffe0b2 100%);
        }

        .temple-wrapper {
            display: flex;
            flex-direction: column;
            align-items: center;
            width: 100%;
            max-width: 500px;
            padding: 20px;
        }

        /* Minimalist Temple Gopuram Graphic Shape */
        .temple-graphic {
            width: 240px;
            height: auto;
            fill: #a62626;
            filter: drop-shadow(0px 8px 12px rgba(0,0,0,0.15));
        }

        /* Bell placed down/below the temple structure */
        .bell-box {
            margin-top: -10px; 
            margin-bottom: 25px;
            transform-origin: top center;
            display: inline-block;
        }

        .bell-box.swing-active {
            animation: swingBell 0.5s ease-in-out infinite alternate;
        }

        .temple-bell {
            font-size: 4.5rem;
            color: #d4af37;
            cursor: pointer;
            filter: drop-shadow(0 4px 6px rgba(0,0,0,0.2));
            display: block;
        }

        @keyframes swingBell {
            0% { transform: rotate(-22deg); }
            100% { transform: rotate(22deg); }
        }

        .bless-btn {
            background-color: #a62626;
            color: white;
            padding: 14px 45px;
            font-size: 1.25rem;
            border: none;
            border-radius: 30px;
            cursor: pointer;
            font-weight: 600;
            box-shadow: 0 5px 15px rgba(166, 38, 38, 0.35);
            transition: background 0.2s, transform 0.2s;
        }

        .bless-btn:hover {
            background-color: #c23030;
            transform: scale(1.03);
        }

        .telugu-blessings {
            margin-top: 30px;
            font-size: 1.65rem;
            color: #3e1b04;
            font-weight: bold;
            line-height: 1.8;
            text-align: center;
            opacity: 0;
            transition: opacity 0.6s ease-in-out;
            padding: 0 15px;
        }

        .translation-text {
            font-size: 1.1rem;
            color: #6d4c41;
            display: block;
            margin-top: 8px;
            font-weight: normal;
            font-style: italic;
        }
    </style>
</head>
<body>

    <div id="page1" class="page active">
        <div class="curtain-container" id="curtainWrapper">
            <div class="curtain left"></div>
            <div class="curtain-button" onclick="revealCurtains()" title="Open Curtains"></div>
            <div class="curtain right"></div>
        </div>
        <div class="welcome-text">
            <h1>Happy Birthday, Amma! ❤️</h1>
            <p style="font-size: 1.2rem;">Wishing the best mother in the universe a spectacular day.</p>
            <button class="next-btn" onclick="goToPage(2)">Next Surprise ✨</button>
        </div>
    </div>

    <div id="page2" class="page">
        <h2 id="giftTitle" style="color: #e74c3c; margin-bottom: 40px; font-size: 1.8rem; text-align: center; padding: 0 15px;">Tap the revolving box to unwrap your gift!</h2>
        <div class="gift-container" onclick="openGiftBox(this)">
            <div class="gift-box" id="spinningBox">
                <div class="gift-face face-front"></div>
                <div class="gift-face face-back"></div>
                <div class="gift-face face-left"></div>
                <div class="gift-face face-right"></div>
                <div class="gift-face face-top"></div>
                <div class="gift-face face-bottom"></div>
            </div>
        </div>
        <div id="cakeBursts"></div>
    </div>

    <div id="page3" class="page">
        <div class="temple-wrapper">
            <svg class="temple-graphic" viewBox="0 0 100 100">
                <path d="M50 2 L38 20 L62 20 Z M40 20 L32 40 L68 40 L60 20 Z M34 40 L24 65 L76 65 L66 40 Z M26 65 L16 95 L84 95 L74 65 Z M44 72 L44 95 L56 95 L56 72 Z"/>
            </svg>

            <div class="bell-box" id="bellContainer">
                <span class="temple-bell" onclick="ringAndBless()">🔔</span>
            </div>

            <button class="bless-btn" onclick="ringAndBless()">Press for Blessings 🙏</button>
            
            <div class="telugu-blessings" id="blessingsOutput"></div>
        </div>
    </div>

    <script>
        // Page Navigation Controller
        function goToPage(pageNum) {
            document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
            document.getElementById(`page${pageNum}`).classList.add('active');
        }

        // Scene 1: Curtain parting animation
        function revealCurtains() {
            document.getElementById('curtainWrapper').classList.add('curtains-open');
        }

        // Scene 2: Gift unwrap and cake explosion logic
        let giftOpened = false;
        function openGiftBox(containerElement) {
            if (giftOpened) return;
            giftOpened = true;

            // Stop rotation spin and vanish the box container instantly
            document.getElementById('spinningBox').style.animation = 'none';
            containerElement.style.transform = 'scale(0)';
            containerElement.style.transition = 'transform 0.4s ease-out';
            document.getElementById('giftTitle').innerText = "Look at all the sweet treats!";

            const cakeContainer = document.getElementById('cakeBursts');
            const cakeTypes = ['🎂', '🍰', '🧁', '✨'];

            // Instantiate multiple floating cake objects flying outward
            for (let i = 0; i < 30; i++) {
                const element = document.createElement('div');
                element.className = 'cake-particle';
                element.innerText = cakeTypes[Math.floor(Math.random() * cakeTypes.length)];
                
                element.style.left = '50%';
                element.style.top = '50%';
                cakeContainer.appendChild(element);

                // Math angles to spread elements outward radially from the core box coordinates
                const angle = Math.random() * Math.PI * 2;
                const radius = 140 + Math.random() * 220;
                const targetX = Math.cos(angle) * radius;
                const targetY = Math.sin(angle) * radius;

                setTimeout(() => {
                    element.style.opacity = '1';
                    element.style.transform = `translate(-50%, -50%) translate(${targetX}px, ${targetY}px) scale(1.3) rotate(${Math.random() * 40 - 20}deg)`;
                }, 50);
            }

            // Move onwards automatically to the next page once the burst completes
            setTimeout(() => {
                goToPage(3);
            }, 2500);
        }

        // Scene 3: Audio chime synthesizer & script animation
        function playBellAudio() {
            try {
                // Synthesizes a golden bell tone dynamically inside the browser context
                const AudioContext = window.AudioContext || window.webkitAudioContext;
                if (!AudioContext) return;
                
                const audioCtx = new AudioContext();
                const oscillator = audioCtx.createOscillator();
                const gainNode = audioCtx.createGain();
                
                oscillator.type = 'sine';
                oscillator.frequency.setValueAtTime(840, audioCtx.currentTime); // Metallic high pitch
                
                gainNode.gain.setValueAtTime(0.4, audioCtx.currentTime);
                gainNode.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 1.8); // Long echo ringing decay
                
                oscillator.connect(gainNode);
                gainNode.connect(audioCtx.destination);
                
                oscillator.start();
                oscillator.stop(audioCtx.currentTime + 1.8);
            } catch (err) {
                console.log("Audio play blocked until gesture interaction.");
            }
        }

        function ringAndBless() {
            const bell = document.getElementById('bellContainer');
            const output = document.getElementById('blessingsOutput');
            
            // Toggle swinging movement visual class
            bell.classList.add('swing-active');
            playBellAudio();

            setTimeout(() => {
                bell.classList.remove('swing-active');
            }, 1500);

            // Print beautiful traditional Telugu blessing scripts
            output.innerHTML = `
                ఆయురారోగ్య ఐశ్వర్యాభివృద్ధిరస్తు! 🌸
                <span class="translation-text">(May you be blessed with long life, health, and prosperity!)</span>
                <br>
                మాతృదేవోభవ! నూరేళ్ళు చల్లగా ఉండాలమ్మా! 🙏
                <span class="translation-text">(Mother is God! May you live happily for a hundred years, Mom!)</span>
            `;
            output.style.opacity = '1';
        }
    </script>
</body>
</html>
