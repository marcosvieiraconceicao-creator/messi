<!DOCTYPE html>
<html lang="pt">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lionel Messi - A Lenda Viva</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&family=Playfair+Display:wght@700&display=swap');
        
        :root {
            --gold: #FFD700;
            --blue: #0A2540;
            --light-blue: #00B4D8;
        }
        
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: 'Roboto', sans-serif;
            line-height: 1.7;
            color: #333;
            background: linear-gradient(135deg, #0A2540 0%, #1E3A8A 100%);
        }
        
        header {
            background: rgba(10, 37, 64, 0.95);
            position: fixed;
            width: 100%;
            z-index: 1000;
            backdrop-filter: blur(10px);
        }
        
        nav {
            max-width: 1300px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 2rem;
        }
        
        .logo {
            font-family: 'Playfair Display', serif;
            font-size: 2.2rem;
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
            transition: color 0.3s;
        }
        
        nav a:hover { color: var(--gold); }
        
        .hero {
            height: 100vh;
            background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.7)), url('https://picsum.photos/id/1015/1920/1080') center/cover;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: white;
            margin-top: 70px;
        }
        
        .hero h1 {
            font-family: 'Playfair Display', serif;
            font-size: 5rem;
            margin-bottom: 1rem;
        }
        
        .hero p {
            font-size: 1.8rem;
            max-width: 700px;
        }
        
        section { padding: 80px 20px; max-width: 1300px; margin: 0 auto; }
        .section-title {
            text-align: center;
            font-size: 3rem;
            color: white;
            margin-bottom: 3rem;
        }
        
        .section-title:after {
            content: '';
            display: block;
            width: 100px;
            height: 5px;
            background: var(--gold);
            margin: 15px auto;
        }
        
        .bio { background: white; color: #222; }
        .timeline { background: #0F1C2E; color: white; }
        .achievements, .stats { background: white; color: #222; }
        
        .timeline-item {
            display: flex;
            gap: 30px;
            margin: 50px 0;
            align-items: flex-start;
        }
        
        .timeline-year {
            min-width: 140px;
            font-size: 2.8rem;
            font-weight: bold;
            color: var(--gold);
            text-align: right;
        }
        
        .timeline-content {
            flex: 1;
            background: rgba(255,255,255,0.1);
            padding: 25px;
            border-radius: 12px;
            border-left: 5px solid var(--gold);
        }
        
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
        }
        
        .card {
            background: #f8f9fa;
            border-radius: 16px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0,0,0,0.15);
            transition: transform 0.3s;
        }
        
        .card:hover { transform: translateY(-10px); }
        
        .card img {
            width: 100%;
            height: 220px;
            object-fit: cover;
        }
        
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 30px;
            text-align: center;
        }
        
        .stat-item h3 {
            font-size: 3.5rem;
            color: var(--gold);
            margin-bottom: 8px;
        }
        
        footer {
            background: #0A2540;
            color: white;
            text-align: center;
            padding: 50px 20px;
        }
        
        @media (max-width: 768px) {
            .hero h1 { font-size: 3.2rem; }
            .timeline-item { flex-direction: column; text-align: center; }
            .timeline-year { text-align: center; min-width: auto; }
        }
    </style>
</head>
<body>

    <header>
        <nav>
            <div class="logo">MESSI 10</div>
            <ul>
                <li><a href="#home">Início</a></li>
                <li><a href="#bio">Biografia</a></li>
                <li><a href="#timeline">Linha do Tempo</a></li>
                <li><a href="#achievements">Conquistas</a></li>
                <li><a href="#stats">Estatísticas</a></li>
            </ul>
        </nav>
    </header>

    <section id="home" class="hero">
        <div>
            <h1>Lionel Andrés Messi</h1>
            <p>A Maior Lenda do Futebol Mundial</p>
            <p style="margin-top:20px; font-size:1.4rem;">8× Ballon d'Or • Campeão do Mundo 2022 • GOAT</p>
        </div>
    </section>

    <section id="bio" class="bio">
        <h2 class="section-title">Biografia</h2>
        <div style="max-width:900px; margin:0 auto; padding:0 20px; font-size:1.15rem;">
            <p><strong>Lionel Messi</strong> nasceu em 24 de junho de 1987 em Rosario, Argentina. Desde criança demonstrou um talento extraordinário pelo futebol, mas aos 11 anos foi diagnosticado com deficiência de hormônio do crescimento, um tratamento caro que sua família não podia pagar.</p>
            
            <p>Em 2000, com apenas 13 anos, Messi foi para a Espanha e ingressou na famosa La Masia, a academia do FC Barcelona. O clube pagou o tratamento médico e apostou no jovem argentino.</p>
            
            <p>Estreou pelo time principal do Barcelona em 2004 com apenas 16 anos. Rapidamente se tornou o melhor jogador do mundo, formando com Iniesta e Xavi um dos meio-campo mais lendários da história do futebol.</p>
            
            <p>Após 17 anos gloriosos no Barcelona (onde ganhou tudo), deixou o clube em 2021 por problemas financeiros do clube. Passou pelo PSG (2021-2023) e em 2023 foi para o Inter Miami, onde continua encantando o mundo.</p>
        </div>
    </section>

    <section id="timeline" class="timeline">
        <h2 class="section-title">Linha do Tempo da Carreira</h2>
        
        <div style="max-width:1100px; margin:0 auto;">
            
            <div class="timeline-item">
                <div class="timeline-year">2004</div>
                <div class="timeline-content">
                    <h3>Estreia pelo Barcelona</h3>
                    <p>Com 16 anos e 11 meses, se torna o jogador mais jovem a estrear pelo Barcelona na La Liga.</p>
                </div>
            </div>
            
            <div class="timeline-item">
                <div class="timeline-year">2009</div>
                <div class="timeline-content">
                    <h3>Primeiro Triplete</h3>
                    <p>Conquista La Liga, Copa del Rey e Champions League. Começa a era dourada do Barcelona.</p>
                </div>
            </div>
            
            <div class="timeline-item">
                <div class="timeline-year">2011-2015</div>
                <div class="timeline-content">
                    <h3>Domínio Absoluto</h3>
                    <p>Ganha 4 Ballon d'Or seguidos (2010-2012-2013-2015). Forma o trio MSN (Messi-Suárez-Neymar) em 2015.</p>
                </div>
            </div>
            
            <div class="timeline-item">
                <div class="timeline-year">2021</div>
                <div class="timeline-content">
                    <h3>Adeus ao Barcelona</h3>
                    <p>Chora ao anunciar sua saída do clube que o formou. Vai para o PSG.</p>
                </div>
            </div>
            
            <div class="timeline-item">
                <div class="timeline-year">2022</div>
                <div class="timeline-content">
                    <h3>Campeão do Mundo</h3>
                    <p>Após uma Copa do Mundo épica no Qatar, Messi levanta o troféu que faltava. É eleito o melhor jogador da competição.</p>
                </div>
            </div>
            
            <div class="timeline-item">
                <div class="timeline-year">2023</div>
                <div class="timeline-content">
                    <h3>Inter Miami</h3>
                    <p>Chega à MLS e imediatamente ganha a Leagues Cup. Continua sendo decisivo mesmo aos 36 anos.</p>
                </div>
            </div>
        </div>
    </section>

    <section id="achievements" class="achievements">
        <h2 class="section-title">Principais Conquistas</h2>
        <div class="grid">
            <div class="card">
                <img src="https://picsum.photos/id/1015/600/400" alt="Barcelona">
                <div style="padding:20px;">
                    <h3>FC Barcelona</h3>
                    <p>10× La Liga<br>7× Copa del Rey<br>4× Champions League<br>3× Mundial de Clubes</p>
                </div>
            </div>
            <div class="card">
                <img src="https://picsum.photos/id/201/600/400" alt="Argentina">
                <div style="padding:20px;">
                    <h3>Seleção Argentina</h3>
                    <p>1× Copa do Mundo (2022)<br>2× Copa América (2021, 2024)<br>1× Finalíssima</p>
                </div>
            </div>
            <div class="card">
                <img src="https://picsum.photos/id/866/600/400" alt="Individual">
                <div style="padding:20px;">
                    <h3>Prêmios Individuais</h3>
                    <p>8× Ballon d'Or<br>6× Chuteira de Ouro<br>Recorde de gols na La Liga</p>
                </div>
            </div>
        </div>
    </section>

    <section id="stats" class="stats">
        <h2 class="section-title">Estatísticas da Carreira</h2>
        <div class="stats-grid">
            <div class="stat-item">
                <h3>850+</h3>
                <p>Gols Oficiais</p>
            </div>
            <div class="stat-item">
                <h3>380+</h3>
                <p>Assistências</p>
            </div>
            <div class="stat-item">
                <h3>45</h3>
                <p>Títulos Coletivos</p>
            </div>
            <div class="stat-item">
                <h3>8</h3>
                <p>Ballon d'Or</p>
            </div>
        </div>
    </section>

    <footer>
        <p>&copy; 2026 • Tributo a Lionel Messi • O Maior de Todos os Tempos</p>
        <p>Feito com paixão pelos fãs que cresceram assistindo à magia do GOAT ⚽</p>
    </footer>

    <script>
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });
    </script>
</body>
</html>
