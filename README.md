# messi
<!DOCTYPE html>
<html lang="pt">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lionel Messi - A Lenda Viva</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&family=Playfair+Display:wght@700&display=swap');
        
        :root {
            --gold: #FFD700;
            --blue: #0A2540;
            --light-blue: #00B4D8;
        }
        
        * { margin: 0; padding: 0; box-sizing: border-box; }
        
        body {
            font-family: 'Roboto', sans-serif;
            line-height: 1.6;
            color: #333;
            background: linear-gradient(135deg, #0A2540 0%, #1E3A8A 100%);
        }
        
        header {
            background: linear-gradient(rgba(10, 37, 64, 0.95), rgba(10, 37, 64, 0.95)), url('https://picsum.photos/id/1015/1920/1080') center/cover no-repeat;
            color: white;
            padding: 1rem 0;
            position: fixed;
            width: 100%;
            z-index: 1000;
        }
        
        nav {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 2rem;
        }
        
        .logo {
            font-family: 'Playfair Display', serif;
            font-size: 2rem;
            color: var(--gold);
        }
        
        nav ul {
            display: flex;
            list-style: none;
            gap: 2rem;
        }
        
        nav a {
            color: white;
            text-decoration: none;
            font-weight: 500;
        }
        
        nav a:hover { color: var(--gold); }
        
        .hero {
            height: 100vh;
            background: linear-gradient(rgba(0,0,0,0.4), rgba(0,0,0,0.6)), url('https://picsum.photos/id/1015/1920/1080') center/cover no-repeat;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: white;
            margin-top: 70px;
        }
        
        .hero h1 {
            font-family: 'Playfair Display', serif;
            font-size: 4.5rem;
            text-shadow: 0 4px 20px rgba(0,0,0,0.8);
        }
        
        .btn {
            display: inline-block;
            background: var(--gold);
            color: #000;
            padding: 1rem 2.5rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: bold;
            margin: 1rem;
            transition: all 0.3s;
        }
        
        .btn:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 30px rgba(255, 215, 0, 0.4);
        }
        
        section { padding: 6rem 0; max-width: 1200px; margin: 0 auto; }
        .section-title {
            text-align: center;
            font-size: 3rem;
            margin-bottom: 3rem;
            color: white;
        }
        
        .section-title:after {
            content: '';
            display: block;
            width: 80px;
            height: 4px;
            background: var(--gold);
            margin: 1rem auto;
        }
        
        .bio, .achievements { background: white; color: #333; }
        .timeline { background: #112233; color: white; }
        
        .timeline-item {
            margin: 4rem 0;
            display: flex;
            gap: 3rem;
            align-items: center;
        }
        
        .timeline-year {
            min-width: 120px;
            font-size: 2.5rem;
            font-weight: bold;
            color: var(--gold);
        }
        
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
            padding: 0 2rem;
        }
        
        .card {
            background: #f8f9fa;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }
        
        .stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 2rem;
            text-align: center;
            padding: 0 2rem;
        }
        
        .stat-number {
            font-size: 3rem;
            font-weight: bold;
            color: var(--gold);
        }
        
        footer {
            background: #0A2540;
            color: white;
            text-align: center;
            padding: 3rem 0;
        }
        
        @media (max-width: 768px) {
            .hero h1 { font-size: 3rem; }
            .timeline-item { flex-direction: column; text-align: center; }
        }
    </style>
</head>
<body>
    <!-- O resto do código continua igual ao que foi gerado -->
    <!-- (Para não ficar muito longo aqui, use o arquivo completo que criei) -->

    <header>
        <nav>
            <div class="logo">M10</div>
            <ul>
                <li><a href="#home">Início</a></li>
                <li><a href="#bio">Biografia</a></li>
                <li><a href="#timeline">Carreira</a></li>
                <li><a href="#achievements">Conquistas</a></li>
                <li><a href="#stats">Estatísticas</a></li>
            </ul>
        </nav>
    </header>

    <section id="home" class="hero">
        <div style="max-width:800px; padding:2rem;">
            <h1>Lionel Messi</h1>
            <p style="font-size:1.8rem;">A Maior Lenda do Futebol</p>
            <p>8 Ballons d'Or • Campeão do Mundo 2022 • GOAT</p>
            <a href="#bio" class="btn">Conheça a História</a>
        </div>
    </section>

    <!-- Outras seções (biografia, linha do tempo, conquistas, etc.) estão no arquivo completo. -->

    <footer>
        <p>&copy; 2026 - Tributo a Lionel Messi</p>
        <p>Feito com ❤️ para os fãs do maior de todos</p>
    </footer>

    <script>
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({ behavior: 'smooth' });
            });
        });
    </script>
</body>
</html>
