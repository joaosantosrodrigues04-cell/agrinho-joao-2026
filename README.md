# tema do meu projeto

projeto desenvolvido para o concurso Agrinho  
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Agrinho 2025 - Campo e Cidade Conectados</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family: Arial, sans-serif;
}

body{
    background:#f4f4f4;
    color:#333;
}

header{
    background:linear-gradient(135deg,#2e7d32,#66bb6a);
    color:white;
    text-align:center;
    padding:40px;
}

header h1{
    font-size:3em;
}

nav{
    background:#1b5e20;
    padding:15px;
    text-align:center;
}

nav a{
    color:white;
    text-decoration:none;
    margin:0 15px;
    font-weight:bold;
}

section{
    padding:40px;
    max-width:1000px;
    margin:auto;
}

.card{
    background:white;
    padding:25px;
    margin:20px 0;
    border-radius:12px;
    box-shadow:0 2px 8px rgba(0,0,0,0.15);
}

h2{
    color:#2e7d32;
    margin-bottom:15px;
}

.imagem{
    width:100%;
    border-radius:10px;
    margin-top:15px;
}

footer{
    background:#1b5e20;
    color:white;
    text-align:center;
    padding:20px;
    margin-top:30px;
}

.botao{
    background:#2e7d32;
    color:white;
    border:none;
    padding:12px 20px;
    border-radius:8px;
    cursor:pointer;
    margin-top:15px;
}

.botao:hover{
    background:#1b5e20;
}

#mensagem{
    margin-top:15px;
    font-weight:bold;
    color:#2e7d32;
}
</style>
</head>

<body>

<header>
    <h1>🌱 Agrinho 2025</h1>
    <p>Festejando a Conexão entre Campo e Cidade</p>
</header>

<nav>
    <a href="#campo">Campo</a>
    <a href="#cidade">Cidade</a>
    <a href="#tecnologia">Tecnologia</a>
</nav>

<section>

    <div class="card" id="campo">
        <h2>🌾 A Importância do Campo</h2>
        <p>
            O campo é responsável pela produção dos alimentos que chegam às nossas mesas.
            Agricultores trabalham diariamente para cultivar frutas, verduras, legumes e grãos.
        </p>

        <img class="imagem"
        src="https://images.unsplash.com/photo-1500937386664-56d1dfef3854?w=1200"
        alt="Plantação">
    </div>

    <div class="card" id="cidade">
        <h2>🏙️ A Importância da Cidade</h2>
        <p>
            A cidade concentra serviços, comércio, educação e tecnologia.
            Ela depende do campo para receber alimentos e matérias-primas.
        </p>

        <img class="imagem"
        src="https://images.unsplash.com/photo-1477959858617-67f85cf4f1df?w=1200"
        alt="Cidade">
    </div>

    <div class="card" id="tecnologia">
        <h2>🚜 Tecnologia no Campo</h2>
        <p>
            A tecnologia ajuda os produtores rurais com drones, sensores,
            irrigação inteligente e máquinas modernas, aumentando a produtividade
            e preservando o meio ambiente.
        </p>

        <button class="botao" onclick="mostrarMensagem()">
            Clique para descobrir uma curiosidade
        </button>

        <p id="mensagem"></p>
    </div>

</section>

<footer>
    <p>Projeto Agrinho - Alura | Desenvolvido por Estudante 🌱</p>
</footer>

<script>
function mostrarMensagem(){
    document.getElementById("mensagem").innerHTML =
    "💡 Curiosidade: Mais de 70% dos alimentos consumidos no Brasil têm origem no campo!";
}
</script>

</body>
</html>
