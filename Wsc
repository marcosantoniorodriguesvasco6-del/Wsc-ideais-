<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ideias de Carreira - WSC</title>
<style>
    body {
        font-family: Arial, sans-serif;
        background: linear-gradient(to right, #1e3c72, #2a5298);
        margin: 0;
        padding: 0;
        color: #fff;
    }
    header {
        background: #111;
        text-align: center;
        padding: 1.5rem 0;
        box-shadow: 0 4px 6px rgba(0,0,0,0.5);
    }
    header h1 {
        margin: 0;
        font-size: 2rem;
    }
    main {
        max-width: 900px;
        margin: 2rem auto;
        background: rgba(255,255,255,0.05);
        padding: 2rem;
        border-radius: 12px;
        box-shadow: 0 4px 15px rgba(0,0,0,0.3);
    }
    label {
        display: block;
        margin-top: 1rem;
        font-weight: bold;
        font-size: 1.1rem;
    }
    select, button {
        margin-top: 0.5rem;
        padding: 0.7rem;
        width: 100%;
        font-size: 1rem;
        border-radius: 6px;
        border: none;
    }
    button {
        background: #ffb703;
        color: #111;
        font-weight: bold;
        cursor: pointer;
        transition: 0.3s;
    }
    button:hover {
        background: #fb8500;
        color: #fff;
    }
    #resultado {
        margin-top: 2rem;
        font-size: 1.2rem;
        background: rgba(0,0,0,0.3);
        padding: 1rem;
        border-radius: 8px;
    }
    ul {
        margin: 0.5rem 0 0 1.5rem;
    }
</style>
</head>
<body>

<header>
    <h1>Ideias de Carreira para WSC</h1>
</header>

<main>
    <label for="nivel">Escolha o nível de dificuldade:</label>
    <select id="nivel">
        <option value="facil">Fácil</option>
        <option value="medio">Médio</option>
        <option value="dificil">Difícil</option>
    </select>

    <label for="preferencia">Preferência de carreira:</label>
    <select id="preferencia">
        <option value="montar_time">Montar um time do zero</option>
        <option value="renovar_lenda">Renovar um time lendário</option>
        <option value="subir_divisao">Subir divisões rapidamente</option>
        <option value="foco_jogador">Focar em desenvolver jogadores jovens</option>
    </select>

    <button onclick="gerarCarreira()">Gerar ideia de carreira</button>

    <div id="resultado"></div>
</main>

<script>
function gerarCarreira() {
    const nivel = document.getElementById('nivel').value;
    const pref = document.getElementById('preferencia').value;

    let sugestao = "";

    if(nivel === "facil") {
        if(pref === "montar_time") {
            sugestao = "Comece com **San Marino U22** e transforme em campeão da liga!";
        }
        if(pref === "renovar_lenda") {
            sugestao = "Escolha um time pequeno com jogadores lendários e devolva-os ao topo.";
        }
        if(pref === "subir_divisao") {
            sugestao = "Escolha um time da 2ª divisão e suba para a 1ª em 3 temporadas.";
        }
        if(pref === "foco_jogador") {
            sugestao = "Desenvolva jovens promissores de academias pequenas até virarem estrelas.";
        }
    } else if(nivel === "medio") {
        if(pref === "montar_time") {
            sugestao = "Escolha um time médio como **Borussia Mönchengladbach** e faça ele campeão da Champions.";
        }
        if(pref === "renovar_lenda") {
            sugestao = "Renove o **Real Betis** com jogadores lendários e dispute títulos nacionais.";
        }
        if(pref === "subir_divisao") {
            sugestao = "Pegue um time da 2ª divisão da Premier League e leve à elite em 5 anos.";
        }
        if(pref === "foco_jogador") {
            sugestao = "Treine jovens médios para se tornarem craques e vender por alto valor de mercado.";
        }
    } else {
        if(pref === "montar_time") {
            sugestao = "Monte um time grande do zero em ligas top e busque ser campeão europeu.";
        }
        if(pref === "renovar_lenda") {
            sugestao = "Escolha **Barcelona** ou **Manchester United** e renove-os após uma fase ruim.";
        }
        if(pref === "subir_divisao") {
            sugestao = "Pegue um time da 3ª divisão e leve à elite em 6 temporadas, mantendo finanças equilibradas.";
        }
        if(pref === "foco_jogador") {
            sugestao = "Foque em jogadores jovens top de academias, transformando-os em estrelas mundiais.";
        }
    }

    // Adiciona dicas extras de jogadores
    sugestao += "\n\n**Dicas de jogadores lendários no WSC:**\n- Zé Rato\n- Rivaldo\n- Shuan\n- Jagger\n- Tobias Otto";

    document.getElementById('resultado').innerHTML = sugestao.replace(/\n/g,"<br>");
}
</script>

</body>
</html>
