<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Agenda Tunggal</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; /* Font lebih formal untuk sentuhan perkantoran */
            margin: 0;
            padding: 0;
            background: linear-gradient(135deg, #4a90e2 0%, #357abd 100%); /* Gradien biru profesional */
            color: #333;
            transition: background 0.3s ease;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
        }
        .dark-mode {
            background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%);
            color: #ecf0f1;
        }
        .content {
            text-align: center;
            padding: 50px 20px;
            background: rgba(255, 255, 255, 0.95); /* Latar putih lebih bersih untuk kesan kantor */
            backdrop-filter: blur(10px);
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1); /* Shadow lebih halus */
            max-width: 600px;
            width: 90%;
            border: 1px solid #e0e0e0; /* Border tipis untuk kesan formal */
        }
        .dark-mode .content {
            background: rgba(44, 62, 80, 0.95);
            border-color: #5d6d7e;
        }
        h1 {
            font-size: 3em;
            margin: 0;
            text-shadow: 1px 1px 2px rgba(0,0,0,0.1); /* Shadow lebih halus */
            animation: fadeIn 1s ease-in;
            color: #2c3e50; /* Warna teks gelap untuk profesional */
        }
        .dark-mode h1 {
            color: #ecf0f1;
        }
        .subtitle {
            font-size: 1.2em;
            margin: 10px 0 30px;
            opacity: 0.8;
            animation: fadeIn 1.5s ease-in;
            font-weight: 300;
        }
        .links {
            display: flex;
            justify-content: center;
            gap: 20px;
            flex-wrap: wrap;
        }
        .link-btn {
            background: linear-gradient(45deg, #3498db, #2980b9); /* Biru profesional */
            color: white;
            padding: 15px 25px;
            border: none;
            border-radius: 25px;
            text-decoration: none;
            font-weight: bold;
            font-size: 1em;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            display: inline-flex;
            align-items: center;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1); /* Shadow halus */
        }
        .link-btn:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0,0,0,0.2);
            background: linear-gradient(45deg, #2980b9, #21618c); /* Biru lebih gelap saat hover */
        }
        .link-btn i {
            margin-right: 10px;
        }
        .toggle-btn {
            position: fixed;
            top: 20px;
            right: 20px;
            background: #3498db; /* Biru konsisten */
            color: white;
            border: none;
            padding: 10px 15px;
            border-radius: 50px;
            cursor: pointer;
            font-size: 1em;
            transition: background 0.3s ease;
            box-shadow: 0 3px 10px rgba(0,0,0,0.1);
        }
        .toggle-btn:hover {
            background: #2980b9;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(-20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        @media (max-width: 768px) {
            h1 {
                font-size: 2em;
            }
            .links {
                flex-direction: column;
                align-items: center;
            }
        }
    </style>
</head>
<body>
    <button class="toggle-btn" onclick="toggleMode()">🌙 Mode Gelap</button>
    <div class="content">
        <h1><i class="fas fa-building"></i> Agenda Tunggal</h1> <!-- Ikon building untuk sentuhan perkantoran -->
        <p class="subtitle">surat masuk dan keluar</p>
        <div class="links">
            <a href="https://script.google.com/macros/s/AKfycbzfHS-SN47SmVRVWMhVZApsM-m3YgTejMu6i37BHEC4aiEmyCFB3FkEphtvRYDhWKm-cA/exec" class="link-btn" target="_blank">
                <i class="fas fa-plus-circle"></i> Input Surat
            </a>
            <a href="https://docs.google.com/spreadsheets/d/1NIIW_IrMOY9NkX2avfSNCdhJ_UE5x84U5tKE19RXySE/edit?usp=sharing" class="link-btn" target="_blank">
                <i class="fas fa-book"></i> Buku Agenda Tunggal
            </a>
        </div>
    </div>
    <script>
        function toggleMode() {
            document.body.classList.toggle('dark-mode');
            const btn = document.querySelector('.toggle-btn');
            btn.textContent = document.body.classList.contains('dark-mode') ? '☀️ Mode Terang' : '🌙 Mode Gelap';
        }
    </script>
</body>
</html>
