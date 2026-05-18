<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
    <title>Эко-вождение | Чистый воздух и экономия</title>
    <!-- Подключение шрифта Inter с Google Fonts для современного вида -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,400;14..32,600;14..32,700;14..32,800&display=swap" rel="stylesheet">
    <!-- Font Awesome 6 (бесплатные иконки) -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: #f5fcf5;
            color: #1a2e1f;
            line-height: 1.4;
            scroll-behavior: smooth;
        }

        .container {
            max-width: 1280px;
            margin: 0 auto;
            padding: 0 24px;
        }

        /* Header / Навбар */
        .navbar {
            background: #ffffffdd;
            backdrop-filter: blur(12px);
            position: sticky;
            top: 0;
            z-index: 100;
            padding: 16px 0;
            border-bottom: 1px solid #c0e0b0;
            box-shadow: 0 2px 10px rgba(0,20,0,0.05);
        }
        .nav-flex {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
        }
        .logo {
            font-size: 1.7rem;
            font-weight: 800;
            background: linear-gradient(135deg, #2b7a3e, #7cb342);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            letter-spacing: -0.3px;
        }
        .logo span {
            font-size: 1.9rem;
        }
        .nav-links {
            display: flex;
            gap: 28px;
            align-items: center;
        }
        .nav-links a {
            text-decoration: none;
            font-weight: 600;
            color: #1e4a2f;
            transition: 0.2s;
        }
        .nav-links a:hover {
            color: #3c9e4c;
        }
        .btn-outline-light {
            background: #2b7a3e;
            color: white !important;
            padding: 8px 20px;
            border-radius: 40px;
            font-weight: 600;
        }
        .btn-outline-light:hover {
            background: #1f5f2e;
            transform: scale(0.97);
        }

        /* Hero секция */
        .hero {
            padding: 60px 0 40px;
            background: linear-gradient(120deg, #e9f7e3, #d4eed0);
            border-radius: 0 0 40px 40px;
            margin-bottom: 40px;
        }
        .hero-grid {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 40px;
        }
        .hero-text {
            flex: 1;
        }
        .hero-text h1 {
            font-size: 3rem;
            font-weight: 800;
            line-height: 1.2;
            color: #0f3b1c;
            margin-bottom: 20px;
        }
        .hero-text p {
            font-size: 1.2rem;
            color: #2b5336;
            max-width: 550px;
            margin-bottom: 30px;
        }
        .hero-stats {
            display: flex;
            gap: 32px;
            margin-top: 20px;
            flex-wrap: wrap;
        }
        .stat {
            background: white;
            padding: 16px 20px;
            border-radius: 32px;
            box-shadow: 0 10px 20px rgba(0,0,0,0.03);
            text-align: center;
            min-width: 120px;
        }
        .stat i {
            font-size: 2rem;
            color: #2e7d32;
        }
        .stat h3 {
            font-size: 1.6rem;
            font-weight: 800;
        }
        .hero-img {
            flex: 0.8;
            background: #c8e6c9;
            border-radius: 48px;
            padding: 20px;
            text-align: center;
        }
        .hero-img i {
            font-size: 10rem;
            color: #2b5e2f;
        }

        /* Преимущества карточки */
        .section {
            padding: 60px 0;
        }
        .section-title {
            text-align: center;
            font-size: 2.2rem;
            font-weight: 800;
            margin-bottom: 48px;
            color: #1b4d2b;
        }
        .cards-grid {
            display: flex;
            flex-wrap: wrap;
            gap: 32px;
            justify-content: center;
        }
        .card {
            background: white;
            border-radius: 32px;
            padding: 28px 24px;
            flex: 1;
            min-width: 240px;
            box-shadow: 0 12px 28px rgba(0,0,0,0.05);
            transition: all 0.25s ease;
            text-align: center;
            border: 1px solid #daf1d4;
        }
        .card:hover {
            transform: translateY(-6px);
            border-color: #9fdf8c;
        }
        .card i {
            font-size: 2.8rem;
            color: #3c9e4c;
            margin-bottom: 20px;
        }
        .card h3 {
            font-size: 1.6rem;
            margin-bottom: 12px;
        }
        .card p {
            color: #3b5c3f;
        }

        /* Секция экономии + техники (два в одном) */
        .eco-numbers {
            background: #eef6ea;
            border-radius: 48px;
            padding: 48px 32px;
            margin: 32px 0;
        }
        .flex-two {
            display: flex;
            flex-wrap: wrap;
            gap: 40px;
            justify-content: space-between;
        }
        .saving-box {
            flex: 1;
            background: white;
            border-radius: 32px;
            padding: 28px;
        }
        .saving-box h3 {
            font-size: 1.8rem;
            margin-bottom: 12px;
        }
        .saving-list {
            margin-top: 20px;
            list-style: none;
        }
        .saving-list li {
            margin: 16px 0;
            font-weight: 500;
            display: flex;
            align-items: center;
            gap: 12px;
        }
        .tech-list {
            flex: 1.2;
            background: #1f3d2c;
            color: white;
            border-radius: 32px;
            padding: 28px;
        }
        .tech-list h3 {
            color: #c8f0b8;
            font-size: 1.8rem;
        }
        .tech-steps {
            margin-top: 20px;
            counter-reset: step;
        }
        .tech-steps div {
            counter-increment: step;
            margin-bottom: 18px;
            font-weight: 500;
            font-size: 1.05rem;
            display: flex;
            align-items: baseline;
            gap: 12px;
        }
        .tech-steps div::before {
            content: counter(step);
            background: #7cb342;
            color: #1e3a1f;
            font-weight: bold;
            width: 28px;
            height: 28px;
            border-radius: 30px;
            display: inline-flex;
            align-items: center;
            justify-content: center;
        }

        /* Преимущества эко-авто */
        .eco-cars {
            background: #fff8e7;
            border-radius: 48px;
            padding: 48px 32px;
        }
        .badge-group {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
            justify-content: center;
            margin-top: 32px;
        }
        .badge {
            background: white;
            border-radius: 100px;
            padding: 12px 28px;
            font-weight: 600;
            display: inline-flex;
            align-items: center;
            gap: 12px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.05);
        }
        .badge i {
            font-size: 1.4rem;
            color: #4caf50;
        }

        /* CTA / Футер */
        .footer {
            background: #1a3a24;
            color: #d9f0cf;
            border-radius: 40px 40px 0 0;
            padding: 48px 0 32px;
            margin-top: 40px;
        }
        .footer-content {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            align-items: center;
            gap: 24px;
        }
        .footer-logo {
            font-size: 1.6rem;
            font-weight: 800;
        }
        .social-icons a {
            color: white;
            font-size: 1.8rem;
            margin: 0 10px;
            transition: 0.2s;
        }
        .social-icons a:hover {
            color: #b9f6a7;
        }
        .contact-info {
            font-size: 1rem;
        }
        .copyright {
            text-align: center;
            margin-top: 40px;
            font-size: 0.8rem;
            opacity: 0.7;
        }
        button, .fake-btn {
            background: #2e7d32;
            border: none;
            color: white;
            padding: 12px 28px;
            border-radius: 40px;
            font-weight: 700;
            cursor: pointer;
            transition: 0.2s;
        }
        button:hover {
            background: #1b5e20;
        }

        @media (max-width: 800px) {
            .hero-text h1 { font-size: 2.2rem; }
            .nav-flex { flex-direction: column; gap: 12px; }
        }
    </style>
</head>
<body>
    <nav class="navbar">
        <div class="container nav-flex">
            <div class="logo"><span>🌱</span> ЭКО-ДРАЙВЕР</div>
            <div class="nav-links">
                <a href="#benefits">Преимущества</a>
                <a href="#technics">Техники</a>
                <a href="#ecoauto">Эко-авто</a>
                <a href="#contact" class="btn-outline-light">Присоединиться</a>
            </div>
        </div>
    </nav>

    <header class="hero">
        <div class="container hero-grid">
            <div class="hero-text">
                <h1>Эко-вождение<br> Ваш путь к чистому воздуху</h1>
                <p>Снижайте расход топлива до 30%, заботьтесь об экологии и повышайте безопасность на дороге.</p>
                <div class="hero-stats">
                    <div class="stat"><i class="fas fa-gas-pump"></i><h3>-30%</h3><p>топлива</p></div>
                    <div class="stat"><i class="fas fa-leaf"></i><h3>-25%</h3><p>CO₂</p></div>
                    <div class="stat"><i class="fas fa-shield-alt"></i><h3>Безопаснее</h3><p>плавная езда</p></div>
                </div>
            </div>
            <div class="hero-img">
                <i class="fas fa-car-side"></i>
                <p style="margin-top: 8px;">⚡ ЭКО-ДРАЙВЕР: будущее начинается сегодня</p>
            </div>
        </div>
    </header>

    <main class="container" id="benefits">
        <!-- Блок преимуществ основных -->
        <div class="section">
            <h2 class="section-title">Почему эко-вождение?</h2>
            <div class="cards-grid">
                <div class="card"><i class="fas fa-wallet"></i><h3>Снижение расходов</h3><p>Экономия до 30% на топливе и обслуживании</p></div>
                <div class="card"><i class="fas fa-cloud-sun"></i><h3>Меньше выбросов</h3><p>Снижение CO₂ и защита окружающей среды</p></div>
                <div class="card"><i class="fas fa-car-crash"></i><h3>Безопасность на дороге</h3><p>Плавное вождение снижает риск аварий</p></div>
                <div class="card"><i class="fas fa-heartbeat"></i><h3>Забота о здоровье</h3><p>Чистый воздух для всех</p></div>
            </div>
        </div>

        <!-- Экономия в цифрах + техники (совмещённый блок из брошюры) -->
        <div class="eco-numbers" id="technics">
            <div class="flex-two">
                <div class="saving-box">
                    <h3><i class="fas fa-dollar-sign"></i> Экономия в год:</h3>
                    <ul class="saving-list">
                        <li><i class="fas fa-gas-pump"></i> Топливо: до 24 000 ₽</li>
                        <li><i class="fas fa-wrench"></i> Сервис: меньше износ</li>
                        <li><i class="fas fa-gavel"></i> Штрафы: снижение рисков</li>
                    </ul>
                    <p style="margin-top: 20px; font-weight: 600;">💰 Экономия до 30% на бензине и обслуживании</p>
                </div>
                <div class="tech-list">
                    <h3><i class="fas fa-list-ol"></i> Техники эко-вождения</h3>
                    <div class="tech-steps">
                        <div>Соблюдайте дистанцию</div>
                        <div>Плавная езда (разгон/торможение)</div>
                        <div>Правильное давление в шинах</div>
                        <div>Меньше вес в багажнике</div>
                        <div>Использование круиз-контроля</div>
                    </div>
                    <p style="margin-top: 20px; font-size: 0.9rem;">✨ Простые правила для экономии и экологии</p>
                </div>
            </div>
        </div>

        <!-- Преимущества эко-автомобилей -->
        <div class="section" id="ecoauto">
            <div class="eco-cars">
                <h2 class="section-title" style="margin-bottom: 16px;">Преимущества эко-автомобилей</h2>
                <div class="badge-group">
                    <div class="badge"><i class="fas fa-smog"></i> Снижение выбросов CO₂</div>
                    <div class="badge"><i class="fas fa-car-battery"></i> Электромобили и гибриды</div>
                    <div class="badge"><i class="fas fa-hand-holding-usd"></i> Госсубсидии и льготы (налоги, парковка)</div>
                    <div class="badge"><i class="fas fa-volume-off"></i> Тихая езда и комфорт</div>
                </div>
                <div style="text-align: center; margin-top: 32px;">
                    <span class="badge" style="background: #2e7d32; color: white;"><i class="fas fa-bolt"></i> ЭКО-ДРАЙВЕР | Будущее начинается сегодня</span>
                </div>
            </div>
        </div>

        <!-- Call to action + контакты как в флаере -->
        <div style="background: #d0ebc0; border-radius: 48px; padding: 40px 24px; text-align: center; margin: 40px 0;">
            <h2 style="font-size: 2rem;">Присоединяйтесь к эко-движению сегодня!</h2>
            <p style="margin: 16px 0; font-size: 1.2rem;">Выбирайте чистый воздух, экономию и заботу о здоровье.</p>
            <button id="joinBtn">🌿 Стать ЭКО-водителем</button>
        </div>
    </main>

    <footer class="footer" id="contact">
        <div class="container footer-content">
            <div class="footer-logo">🌱 ЭКО-ДРАЙВЕР</div>
            <div class="contact-info">
                <i class="fas fa-globe"></i> www.экодрайвер.рф <br>
                <i class="fas fa-phone-alt"></i> +7 800 123-4567
            </div>
            <div class="social-icons">
                <a href="#"><i class="fab fa-vk"></i></a>
                <a href="#"><i class="fab fa-telegram"></i></a>
                <a href="#"><i class="fab fa-youtube"></i></a>
            </div>
        </div>
        <div class="container copyright">
            <p>© 2025 Эко-вождение — ваш путь к чистому воздуху и экономии ресурсов</p>
        </div>
    </footer>

    <script>
        // интерактивная кнопка с алертом
        const btn = document.getElementById('joinBtn');
        if(btn) {
            btn.addEventListener('click', () => {
                alert('🌍 Спасибо! Присоединяйтесь к эко-движению. \nПлавного пути и чистого воздуха!');
            });
        }
        // плавный скролл для навигации
        document.querySelectorAll('.nav-links a, .btn-outline-light').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                const hash = this.getAttribute('href');
                if(hash && hash.startsWith('#')) {
                    e.preventDefault();
                    const target = document.querySelector(hash);
                    if(target) {
                        target.scrollIntoView({ behavior: 'smooth', block: 'start' });
                    }
                }
            });
        });
    </script>
</body>
</html>
