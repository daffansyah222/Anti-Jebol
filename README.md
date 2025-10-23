<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Anti Jebol Squad</title>
    <style>
        body {
            background: linear-gradient(45deg, #0c0c2b, #1a1a4b, #2d1b69, #4a1c7a);
            background-size: 400% 400%;
            animation: galaxyMove 8s ease infinite;
            margin: 0;
            padding: 20px;
            min-height: 100vh;
            color: white;
            font-family: Arial, sans-serif;
            text-align: center;
        }

        @keyframes galaxyMove {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        .glass-card {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 30px;
            margin: 20px auto;
            max-width: 600px;
            border: 1px solid rgba(255, 255, 255, 0.2);
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
        }

        .members-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 15px;
            margin-top: 20px;
        }

        .member-card {
            background: rgba(255, 255, 255, 0.15);
            padding: 15px;
            border-radius: 15px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            transition: transform 0.3s ease;
        }

        .member-card:hover {
            transform: translateY(-5px);
            background: rgba(255, 255, 255, 0.2);
        }

        .member-role {
            color: #ffd700;
            font-weight: bold;
            font-size: 14px;
        }

        .member-name {
            font-weight: bold;
            margin: 5px 0;
        }

        .stars {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: -1;
        }

        .star {
            position: absolute;
            background: white;
            border-radius: 50%;
            animation: twinkle 3s infinite;
        }

        @keyframes twinkle {
            0%, 100% { opacity: 0.3; }
            50% { opacity: 1; }
        }

        .squad-title {
            background: linear-gradient(45deg, #ffd700, #ff6b6b, #4ecdc4);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            font-size: 2.5em;
            margin: 0;
        }
    </style>
</head>
<body>
    <!-- Efek bintang-bintang -->
    <div class="stars" id="stars"></div>

    <div class="glass-card">
        <h1 class="squad-title">🌟Anti Jebol</h1>
        <p style="font-size: 18px; margin: 10px 0;">7 pemain, 1 Misi - Tidak Pernah Jebol!</p>
    </div>

    <div class="glass-card">
        <h3>🚀 Tentang Kami</h3>
        <p>Kami adalah 7 sekawan yang bersatu membentuk squad terkuat di jagat raya!</p>
        <p><strong>"Bersatu kita teguh, bercerai kita jebol!"</strong></p>
    </div>

    <div class="glass-card">
        <h3>⭐ ANGGOTA SQUAD ⭐</h3>
        <div class="members-grid">
            <!-- Anggota 1 -->
            <div class="member-card">
                <div class="member-role">👑 Ketua</div>
                <div class="member-name">Dapp</div>
                <div>Pemimpin strategi dan penentu arah</div>
            </div>

            <!-- Anggota 2 -->
            <div class="member-card">
                <div class="member-role">Jungler Utama</div>
                <div class="member-name">JackI</div>
                <div>Kadang telat retri tapi jago</div>
            </div>

            <!-- Anggota 3 -->
            <div class="member-card">
                <div class="member-role">Mage Tengil</div>
                <div class="member-name">BungHimm</div>
                <div>Suka banget recal recal tapi mati</div>
            </div>

            <!-- Anggota 4 -->
            <div class="member-card">
                <div class="member-role">Si Exp Tahan Banting</div>
                <div class="member-name">Lee Kocak</div>
                <div>suka rotasi tapi lupa lane</div>
            </div>

            <!-- Anggota 5 -->
            <div class="member-card">
                <div class="member-role">Goldlaner Utama</div>
                <div class="member-name">Jayy</div>
                <div>Cuman bisa Hanabi</div>
            </div>

            <!-- Anggota 6 -->
            <div class="member-card">
                <div class="member-role">Exp Cadangan</div>
                <div class="member-name">Bran</div>
                <div>kadang telat join war kadang cuman 1 lane</div>
            </div>

            <!-- Anggota 7 -->
            <div class="member-card">
                <div class="member-role">tanker idaman</div>
                <div class="member-name">Langg</div>
                <div>Main Tigreal bagus tapi kadang montage natalia</div>
            </div>
        </div>
    </div>

    <div class="glass-card">
        <h3>Source</h3>
        <p><strong>Website dibuat oleh</strong>Dapp Si Tampan</p>
        <p><strong>Visi:</strong> Menginspirasi generasi muda untuk selalu solid dan pantang menyerah!</p>
    </div>

    <script>
        // Buat efek bintang
        const stars = document.getElementById('stars');
        for (let i = 0; i < 150; i++) {
            const star = document.createElement('div');
            star.className = 'star';
            star.style.width = Math.random() * 3 + 'px';
            star.style.height = star.style.width;
            star.style.left = Math.random() * 100 + '%';
            star.style.top = Math.random() * 100 + '%';
            star.style.animationDelay = Math.random() * 5 + 's';
            stars.appendChild(star);
        }
    </script>
</body>
</html>
