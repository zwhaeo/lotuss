# lotuss
kullaniciadi.github.io
<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<title>Partnerim olur musun?</title>
<style>
  body {
    background-color: black;
    color: purple;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    height: 100vh;
    font-family: Helvetica, sans-serif;
    text-align: center;
  }
  button {
    background-color: purple;
    color: white;
    font-size: 20px;
    padding: 10px 20px;
    margin-top: 20px;
    border: none;
    cursor: pointer;
    border-radius: 8px;
  }
  canvas {
    margin-top: 20px;
  }
</style>
</head>
<body>

<h1 style="font-style: italic;">Partnerim olur musun?</h1>
<button id="yesButton">Evet</button>
<canvas id="heartCanvas" width="400" height="400"></canvas>

<script>
const canvas = document.getElementById('heartCanvas');
const ctx = canvas.getContext('2d');
ctx.translate(200, 200); // Ortaya taşı

function drawHeart() {
    ctx.clearRect(-200, -200, 400, 400);
    ctx.strokeStyle = 'purple';
    ctx.beginPath();
    for (let i = 0; i < 2550; i++) {
        let t = i * 0.01;
        let x = 16 * Math.pow(Math.sin(t), 3);
        let y = 13 * Math.cos(t) - 5*Math.cos(2*t) - 2*Math.cos(3*t) - Math.cos(4*t);
        if (i === 0) ctx.moveTo(x*15, -y*15);
        else ctx.lineTo(x*15, -y*15);
    }
    ctx.stroke();
}

document.getElementById('yesButton').addEventListener('click', drawHeart);
</script>

</body>
</html>
