<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Agro Forte, Futuro Sustentável</title>
    <style>
        /* Reset básico */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            color: #333;
            line-height: 1.6;
            background-color: #f9f9f9;
        }

        /* Cabeçalho / Menu */
        header {
            background-color: #1b4332;
            padding: 20px 10%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        header .logo {
            color: #fff;
            font-size: 24px;
            font-weight: bold;
        }

        header .logo span {
            color: #52b788;
        }

        nav a {
            color: #fff;
            text-decoration: none;
            margin-left: 20px;
            font-weight: 500;
            transition: color 0.3s;
        }

        nav a:hover {
            color: #52b788;
        }

        /* Seção Hero (Banner Principal) */
        .hero {
            background: linear-gradient(rgba(0, 0, 0, 0.6), rgba(0, 0, 0, 0.6)), url('https://images.unsplash.com/photo-1500937386664-56d1dfef3854?auto=format&fit=crop&w=1920&q=80') no-repeat center center/cover;
            height: 70vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            color: #fff;
            padding: 0 20px;
        }

        .hero h1 {
            font-size: 48px;
            margin-bottom: 20px;
            font-weight: 800;
        }

        .hero p {
            font-size: 20px;
            max-width: 600px;
            margin-bottom: 30px;
        }

        .btn {
            background-color: #52b788;
            color: #fff;
            padding: 12px 30px;
            text-decoration: none;
            border-radius: 5px;
            font-weight: bold;
            transition: background 0.3s;
        }

        .btn:hover {
            background-color: #40916c;
        }

        /* Seções Gerais */
        section {
            padding: 80px 10%;
        }

        .section-title {
            text-align: center;
            font-size: 32px;
            color: #1b4332;
            margin-bottom: 40px;
            position: relative;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 60px;
            height: 4px;
            background-color: #52b788;
            margin: 10px auto 0;
            border-radius: 2px;
        }

        /* Sobre o Tema */
        #sobre p {
            font-size: 18px;
            text-align: center;
            max-width: 800px;
            margin: 0 auto;
            color: #555;
        }

        /* Pilares (Grid de Cards) */
        .grid-pilares {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
            margin-top: 20px;
        }

        .card {
            background: #fff;
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
            text-align: center;
            border-top: 5px solid #52b788;
            transition: transform 0.3s;
        }

        .card:hover {
            transform: translateY(-5px);
        }

        .card h3 {
            color: #1b4332;
            margin-bottom: 15px;
            font-size: 22px;
        }

        .card p {
            color: #666;
            font-size: 16px;
        }

        /* Seção de Destaque / Estatísticas */
        .stats {
            background-color: #1b4332;
            color: #fff;
            text-align: center;
        }

        .grid-stats {
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
            gap: 20px;
        }

        .stat-item h2 {
            font-size: 42px;
            color: #52b788;
        }

        /* Contato */
        #contato form {
            max-width: 600px;
            margin: 0 auto;
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        #contato input, #contato textarea {
            width: 100%;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 16px;
        }

        #contato button {
            background-color: #1b4332;
            color: white;
            border: none;
            padding: 15px;
            font-size: 16px;
            font-weight: bold;
            border-radius: 5px;
            cursor: pointer;
            transition: background 0.3s;
        }

        #contato button:hover {
            background-color: #122c21;
        }

        /* Rodapé */
        footer {
            background-color: #111;
            color: #aaa;
            text-align: center;
            padding: 20px;
            font-size: 14px;
        }

        /* Responsividade */
        @media (max-width: 768px) {
            header {
                flex-direction: column;
                gap: 15px;
            }
            nav a {
                margin: 0 10px;
            }
            .hero h1 {
                font-size: 32px;
            }
            .grid-stats {
                flex-direction: column;
                gap: 40px;
            }
        }
    </style>
</head>
<body>

    <header>
        <div class="logo">Agro<span>Sustentável</span></div>
        <nav>
            <a href="#sobre">Sobre</a>
            <a href="#pilares">Pilares</a>
            <a href="#dados">Dados</a>
            <a href="#contato">Contato</a>
        </nav>
    </header>

    <section class="hero">
        <h1>Agro Forte, Futuro Sustentável</h1>
        <p>O equilíbrio perfeito entre a alta produtividade no campo e a preservação do nosso meio ambiente.</p>
        <a href="#sobre" class="btn">Saiba Mais</a>
    </section>

    <section id="sobre">
        <h2 class="section-title">O Grande Desafio</h2>
        <p>
            Produzir alimentos para uma população global em constante crescimento exige eficiência e tecnologia. No entanto, o verdadeiro sucesso do agronegócio moderno está em crescer sem esgotar os recursos naturais. Unir a força da produção agrícola com a conservação ambiental é o único caminho para garantir o nosso futuro.
        </p>
    </section>

    <section id="pilares" style="background-color: #f0f7f4;">
        <h2 class="section-title">Nossos Pilares</h2>
        <div class="grid-pilares">
            <div class="card">
                <h3>Tecnologia no Campo</h3>
                <p>Uso de agricultura de precisão, drones e sensores para otimizar o uso de água, fertilizantes e defensivos, reduzindo o desperdício.</p>
            </div>
            <div class="card">
                <h3>Preservação Ativa</h3>
                <p>Manutenção de áreas de reserva legal e proteção de nascentes, integrando florestas nativas às áreas de cultivo e pastagem.</p>
            </div>
            <div class="card">
                <h3>Práticas Circulares</h3>
                <p>Adoção do manejo direto na palha, rotação de culturas e reaproveitamento de resíduos orgânicos para a fertilização do solo.</p>
            </div>
        </div>
    </section>

    <section id="dados" class="stats">
        <h2 class="section-title" style="color: #fff;">O Impacto do Equilíbrio</h2>
        <div class="grid-stats">
            <div class="stat-item">
                <h2>+30%</h2>
                <p>De eficiência hídrica com irrigação inteligente</p>
            </div>
            <div class="stat-item">
                <h2>Zero</h2>
                <p>Desperdício com Logística Verde</p>
            </div>
            <div class="stat-item">
                <h2>100%</h2>
                <p>Compromisso com a Biodiversidade</p>
            </div>
        </div>
    </section>

    <section id="contato">
        <h2 class="section-title">Faça Parte Desse Futuro</h2>
        <form onsubmit="event.preventDefault(); alert('Mensagem enviada com sucesso! Juntos pelo Agro Sustentável.');">
            <input type="text" placeholder="Seu Nome" required>
            <input type="email" placeholder="Seu E-mail" required>
            <textarea rows="5" placeholder="Como você acredita que podemos equilibrar produção e natureza?" required></textarea>
            <button type="submit">Enviar Mensagem</button>
        </form>
    </section>

    <footer>
        <p>&copy; 2026 Agro Forte, Futuro Sustentável. Todos os direitos reservados.</p>
    </footer>

</body>
</html>
