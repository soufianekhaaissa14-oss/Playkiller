# Playkiller
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GameZone</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background: linear-gradient(135deg,#1e3c72,#2a5298);
    color:white;
    min-height:100vh;
}

header{
    text-align:center;
    padding:30px;
}

header h1{
    font-size:3rem;
}

.container{
    max-width:1000px;
    margin:auto;
    padding:20px;
}

.games{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(350px,1fr));
    gap:20px;
}

.card{
    background:rgba(255,255,255,0.1);
    padding:20px;
    border-radius:15px;
    backdrop-filter: blur(10px);
}

h2{
    margin-bottom:15px;
}

button{
    padding:10px 20px;
    border:none;
    border-radius:8px;
    cursor:pointer;
    background:#ff9800;
    color:white;
    font-weight:bold;
    margin:5px;
}

button:hover{
    background:#ffb74d;
}

input{
    padding:10px;
    width:100%;
    margin-bottom:10px;
    border:none;
    border-radius:8px;
}

.result{
    margin-top:10px;
    font-weight:bold;
}

footer{
    text-align:center;
    padding:20px;
    margin-top:30px;
}
</style>
</head>
<body>

<header>
    <h1>🎮 GameZone</h1>
    <p>Juega gratis directamente desde tu navegador</p>
</header>

<div class="container">
    <div class="games">

        <!-- Juego 1 -->
        <div class="card">
            <h2>🔢 Adivina el Número</h2>
            <p>Intenta adivinar un número entre 1 y 100.</p>

            <input type="number" id="guessInput" placeholder="Escribe un número">
            <button onclick="checkGuess()">Comprobar</button>

            <div class="result" id="guessResult"></div>
        </div>

        <!-- Juego 2 -->
        <div class="card">
            <h2>✊✋✌ Piedra, Papel o Tijera</h2>

            <button onclick="play('Piedra')">✊ Piedra</button>
            <button onclick="play('Papel')">✋ Papel</button>
            <button onclick="play('Tijera')">✌ Tijera</button>

            <div class="result" id="rpsResult"></div>
        </div>

    </div>
</div>

<footer>
    © 2026 GameZone
</footer>

<script>
// Adivina el número
const secretNumber = Math.floor(Math.random() * 100) + 1;

function checkGuess(){
    const guess = Number(document.getElementById("guessInput").value);
    const result = document.getElementById("guessResult");

    if(!guess){
        result.textContent = "Introduce un número.";
        return;
    }

    if(guess === secretNumber){
        result.textContent = "🎉 ¡Correcto! Has ganado.";
    }else if(guess < secretNumber){
        result.textContent = "⬆️ Más alto.";
    }else{
        result.textContent = "⬇️ Más bajo.";
    }
}

// Piedra Papel Tijera
function play(player){
    const options = ["Piedra","Papel","Tijera"];
    const cpu = options[Math.floor(Math.random()*3)];

    let result;

    if(player === cpu){
        result = "🤝 Empate";
    }else if(
        (player==="Piedra" && cpu==="Tijera") ||
        (player==="Papel" && cpu==="Piedra") ||
        (player==="Tijera" && cpu==="Papel")
    ){
        result = "🏆 ¡Ganaste!";
    }else{
        result = "💀 Perdiste";
    }

    document.getElementById("rpsResult").innerHTML =
        `Tú: <b>${player}</b><br>CPU: <b>${cpu}</b><br>${result}`;
}
</script>
