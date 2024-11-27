### **CONCEITO**

Moderno, minimalista, simples, intuitivo e inspirado no tipo de layout da Apple

### **MOODBOARD**

image: https://i.ibb.co/wQ66KGT/moodboard-rodelas.png[MOODBOARD]

### **DISSECANDO O CÓDIGO**


<!DOCTYPE html> <!-- Define o tipo de documento como HTML5 -->
<html lang="en"> <!-- Define o elemento raiz e especifica o idioma (inglês) -->
<head>
    <meta charset="UTF-8"> <!-- Define a codificação de caracteres como UTF-8 -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0"> <!-- Define as configurações de viewport para design responsivo -->
    <meta http-equiv="X-UA-Compatible" content="IE=edge"> <!-- Especifica a compatibilidade com o navegador (para o Internet Explorer) -->
    <title>Portfólio Mariana Moura</title> <!-- Define o título da página, exibido na aba do navegador -->
    <link rel="icon" href="https://i.ibb.co/7y3L6Tr/Black-and-White-Minimalist-Monochrome-Letter-M-Professional-Business-Salon-Logo.png" type="image/png"> <!-- Define o ícone da página -->
    <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@300;500&display=swap" rel="stylesheet"> <!-- Link para a fonte 'Roboto' -->
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box; /* Zera margens, preenchimentos e aplica o modelo de box-sizing para todos os elementos */
            font-family: 'Roboto', sans-serif; /* Define a fonte para todo o conteúdo */
        }

        body {
            background-color: #f5f5f7; /* Define a cor de fundo do corpo */
            color: #1d1d1f; /* Define a cor do texto */
        }

        header {
            display: flex; /* Usado para exibir os itens do header em linha */
            justify-content: space-between; /* Espalha o conteúdo para as extremidades */
            align-items: center; /* Alinha os itens verticalmente ao centro */
            padding: 20px 50px; /* Define o preenchimento interno do header */
            background-color: #ffffff; /* Define a cor de fundo do header */
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.05); /* Aplica sombra suave ao header */
            position: fixed; /* Faz o header fixo no topo da página */
            width: 100%; /* Largura do header ocupa toda a tela */
            z-index: 100; /* Garante que o header fique sobre outros elementos */
        }

        .logo {
            width: 20%; /* Reduz o tamanho do logo para 20% da largura disponível */
            max-width: 50px; /* Define um tamanho máximo para o logo */
            margin-right: 15px; /* Espaço à direita do logo */
        }

        header h1 {
            font-size: 24px; /* Tamanho da fonte do título */
            font-weight: 500; /* Peso da fonte */
            margin: 0; /* Remove a margem padrão do título */
        }

        nav {
            margin-left: auto; /* Move a barra de navegação para a extrema direita */
        }

        nav ul {
            list-style: none; /* Remove os marcadores de lista */
            display: flex; /* Exibe os itens da lista em linha */
        }

        nav ul li {
            margin-left: 20px; /* Adiciona espaçamento entre os itens de navegação */
        }

        nav ul li a {
            text-decoration: none; /* Remove o sublinhado do link */
            color: #1d1d1f; /* Define a cor do texto */
            font-weight: 500; /* Define o peso da fonte */
            transition: color 0.3s ease; /* Transição suave para a cor */
        }

        nav ul li a:hover {
            color: #0071e3; /* Altera a cor do link ao passar o mouse */
        }

        .hero {
            height: 100vh; /* Define a altura da seção como 100% da altura da tela */
            display: flex; /* Usado para exibir o conteúdo da seção em coluna */
            flex-direction: column; /* Organiza o conteúdo em coluna */
            align-items: center; /* Alinha os itens horizontalmente ao centro */
            justify-content: center; /* Alinha os itens verticalmente ao centro */
            text-align: center; /* Alinha o texto ao centro */
            background: url('https://i.ibb.co/kxmydW5/Portf-lio-Giorno.png') center center no-repeat; /* Define a imagem de fundo da seção */
            background-size: cover; /* Faz com que a imagem cubra toda a seção */
            position: relative; /* Permite a manipulação de posicionamento */
        }

        .hero h2 {
            font-size: 48px; /* Tamanho da fonte para o título na seção hero */
            color: white; /* Define a cor do texto como branco */
            font-weight: 300; /* Peso da fonte */
        }

        .hero p {
            font-size: 24px; /* Tamanho da fonte para o parágrafo na seção hero */
            color: white; /* Cor do texto */
            margin-top: 10px; /* Espaçamento acima do parágrafo */
            font-weight: 300; /* Peso da fonte */
        }

        .hero a {
            padding: 10px 20px; /* Preenchimento dentro do botão */
            border: 2px solid white; /* Borda branca ao redor do botão */
            color: white; /* Cor do texto do botão */
            text-decoration: none; /* Remove o sublinhado do botão */
            margin-top: 20px; /* Espaçamento acima do botão */
            display: inline-block; /* Faz o botão ocupar só o espaço necessário */
            font-weight: 500; /* Peso da fonte */
            transition: all 0.3s ease; /* Transição suave para todas as propriedades */
        }

        .hero a:hover {
            background-color: white; /* Cor de fundo branca ao passar o mouse */
            color: #1d1d1f; /* Cor do texto ao passar o mouse */
        }

        section {
            padding: 50px 50px; /* Preenchimento da seção */
        }

        .about {
            display: flex; /* Organiza os elementos em linha */
            align-items: flex-start; /* Alinha o conteúdo ao topo */
            justify-content: center; /* Centraliza o conteúdo horizontalmente */
            flex-wrap: wrap; /* Permite que os itens se ajustem conforme o tamanho da tela */
            text-align: left; /* Alinha o texto à esquerda */
            margin-top: 100px; /* Espaço superior antes da seção */
        }

        .about img {
            max-width: 30%; /* Limita o tamanho da imagem */
            border-radius: 0px; /* Define bordas quadradas */
            margin-right: 50px; /* Espaço à direita da imagem */
        }

        .about-text {
            max-width: 45%; /* Limita a largura do texto */
        }

        .about h2 {
            font-size: 56px; /* Tamanho do título na seção sobre */
            margin-bottom: 20px; /* Espaçamento abaixo do título */
            font-weight: 500; /* Peso da fonte */
        }

        .about p {
            font-size: 20px; /* Tamanho do texto do parágrafo */
            line-height: 1.6; /* Espaçamento entre linhas */
            color: #6e6e73; /* Cor do texto */
        }

        .projects {
            text-align: center; /* Alinha o texto da seção de projetos ao centro */
        }

        .projects h2 {
            font-size: 36px; /* Tamanho do título de projetos */
            margin-bottom: 50px; /* Espaçamento abaixo do título */
            font-weight: 500; /* Peso da fonte */
        }

        .projects-grid {
            display: grid; /* Exibe os itens como uma grade */
            grid-template-columns: repeat(3, 1fr); /* Define 3 colunas na grade */
            gap: 20px; /* Espaçamento entre os itens da grade */
        }

        .project {
            background-color: #ffffff; /* Cor de fundo do item do projeto */
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1); /* Sombra suave ao redor do item */
            border-radius: 10px; /* Bordas arredondadas */
            overflow: hidden; /* Oculta qualquer conteúdo que ultrapasse as bordas */
            transition: transform 0.3s ease; /* Transição suave ao passar o mouse */
        }

        .project:hover {
            transform: scale(1.05); /* Aumenta o tamanho do item ao passar o mouse */
        }

        .project img {
            width: 100%; /* Faz a imagem ocupar toda a largura do item */
        }

        .project h3, .project p {
            color: #6e6e73; /* Cor do texto */
        }

        .project h3 {
            font-size: 24px; /* Tamanho do título do projeto */
            margin: 20px; /* Espaçamento ao redor do título */
            font-weight: 500; /* Peso da fonte */
        }

        .project p {
            font-size: 16px; /* Tamanho do texto do parágrafo */
            margin: 0 20px 20px 20px; /* Espaçamento ao redor do texto */
            font-weight: 300; /* Peso da fonte */
        }
    </style>
</head>
<body>
    <header>
        <img class="logo" src="https://i.ibb.co/7y3L6Tr/Black-and-White-Minimalist-Monochrome-Letter-M-Professional-Business-Salon-Logo.png" alt="Logo"> <!-- Logo -->
        <h1>Mariana Moura - Design</h1> <!-- Nome do portfólio -->
        <nav>
            <ul>
                <li><a href="#about">Sobre</a></li> <!-- Link para a seção sobre -->
                <li><a href="#projects">Projetos</a></li> <!-- Link para a seção de projetos -->
                <li><a href="#contact">Contato</a></li> <!-- Link para a seção de contato -->
            </ul>
        </nav>
    </header>

    <div class="hero">
        <h2>Bem-vindo ao meu portfólio</h2>
        <p>Design inovador, criativo e funcional</p>
        <a href="#about">Saiba mais</a>
    </div>

    <section id="about">
        <div class="about">
            <img src="https://i.ibb.co/kxmydW5/Portf-lio-Giorno.png" alt="Imagem sobre Mariana Moura">
            <div class="about-text">
                <h2>Sobre Mim</h2>
                <p>Olá, sou Mariana Moura, uma designer apaixonada por criar experiências visuais únicas e impactantes. Meu trabalho é focado em design de identidade, branding, e projetos digitais. Busco sempre inovar e melhorar minhas habilidades.</p>
            </div>
        </div>
    </section>

    <section id="projects">
        <h2>Meus Projetos</h2>
        <div class="projects-grid">
            <div class="project">
                <img src="https://via.placeholder.com/300" alt="Projeto 1">
                <h3>Projeto 1</h3>
                <p>Descrição do projeto 1.</p>
            </div>
            <div class="project">
                <img src="https://via.placeholder.com/300" alt="Projeto 2">
                <h3>Projeto 2</h3>
                <p>Descrição do projeto 2.</p>
            </div>
            <div class="project">
                <img src="https://via.placeholder.com/300" alt="Projeto 3">
                <h3>Projeto 3</h3>
                <p>Descrição do projeto 3.</p>
            </div>
        </div>
    </section>
</body>
</html>




CÓDIGO DAS PÁGINAS ADJACENTES


<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0"> ------------ Tamanho do conteúdo
    <title>Malas Cruzeiro</title> -------------- Título da guia
    <link rel="icon" href="https://i.ibb.co/HHyx4M3/Design-sem-nome-23.png" type="image/png"> --------- Favcon
</head>
<body>
    <div style="position: relative; width: 100%; height: 0; padding-top: 56.2500%;
    padding-bottom: 0; box-shadow: 0 2px 8px 0 rgba(63,69,81,0.16); margin-top: 1.6em; margin-bottom: 0.9em; overflow: hidden;
    border-radius: 8px; will-change: transform;">
        <iframe loading="lazy" style="position: absolute; width: 100%; height: 100%; top: 0; left: 0; border: none; padding: 0;margin: 0;"
        src="https://www.canva.com/design/DAGXsTfVA3I/PkDMxodKOVUlRB2FYanHFg/view?embed" allowfullscreen="allowfullscreen" allow="fullscreen">
        </iframe>
    </div> ---------------------- Coloca o PDF que desliza pro lado
    <a href="https://www.canva.com/design/DAGXsTfVA3I/PkDMxodKOVUlRB2FYanHFg/view?utm_content=DAGXsTfVA3I&utm_campaign=designshare&utm_medium=embeds&utm_source=link" target="_blank" rel="noopener">Design</a>
</body>
</html>
