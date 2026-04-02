<!DOCTYPE html><html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Pro Sensibilidade</title>
  <style>
    body {
      margin: 0;
      font-family: 'Segoe UI', sans-serif;
      background: linear-gradient(135deg, #0f172a, #020617);
      color: #fff;
    }.container {
  max-width: 400px;
  margin: auto;
  padding: 20px;
}

h1 {
  text-align: center;
  font-size: 26px;
  margin-bottom: 10px;
  color: #22c55e;
}

.card {
  background: rgba(255,255,255,0.05);
  border-radius: 20px;
  padding: 15px;
  margin-top: 15px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.4);
}

select, input, button {
  width: 100%;
  margin-top: 10px;
  padding: 12px;
  border-radius: 12px;
  border: none;
  font-size: 14px;
}

button {
  background: linear-gradient(90deg, #22c55e, #4ade80);
  font-weight: bold;
  cursor: pointer;
  transition: 0.2s;
}

button:hover {
  transform: scale(1.05);
}

.premium {
  border: 1px solid #22c55e;
}

.hidden { display: none; }

.loader {
  text-align: center;
  display: none;
}

  </style>
</head>
<body>
  <div class="container">
    <h1>🔥 Pro Sensibilidade</h1><div class="card">
  <label>Modo:</label>
  <select id="modo">
    <option value="Com DPI">Com DPI</option>
    <option value="Sem DPI">Sem DPI</option>
  </select>

  <label>Nível:</label>
  <select id="sens">
    <option>Alta</option>
    <option>Média</option>
    <option>Baixa</option>
  </select>

  <button onclick="gerar()">Gerar Sensibilidade</button>
  <p id="resultado"></p>
</div>

<div class="card premium">
  <h3>👑 Premium</h3>
  <input type="password" id="senha" placeholder="Senha premium">
  <button onclick="verificarSenha()">Desbloquear</button>

  <div id="conteudoPremium" class="hidden">
    <button onclick="gerarPremium()">Gerar PRO</button>
    <p id="premiumResultado"></p>
  </div>
</div>

<div class="card">
  <p style="font-size:13px; text-align:center;">
    🔐 Premium R$5,90<br>
    PIX: 104.593.312-05
  </p>
</div>

<div class="loader" id="loader">Gerando...</div>

  </div>  <script>
    function gerar() {
      document.getElementById('loader').style.display = 'block';
      setTimeout(() => {
        let valor = Math.floor(Math.random() * 100);
        document.getElementById('resultado').innerText = "Sensibilidade: " + valor;
        document.getElementById('loader').style.display = 'none';
      }, 1000);
    }

    function verificarSenha() {
      let senha = document.getElementById('senha').value;
      if (senha === "121217") {
        document.getElementById('conteudoPremium').classList.remove('hidden');
      } else {
        alert("Senha incorreta");
      }
    }

    function gerarPremium() {
      document.getElementById('loader').style.display = 'block';
      setTimeout(() => {
        let valor = Math.floor(Math.random() * 200) + 100;
        document.getElementById('premiumResultado').innerText = "PRO: " + valor;
        document.getElementById('loader').style.display = 'none';
      }, 1200);
    }
  </script></body>
</html>
