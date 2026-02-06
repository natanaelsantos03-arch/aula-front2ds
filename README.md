<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>GOIABA 🍐</title>
  <style>
    body {
      margin: 0;
      font-family: "Comic Sans MS", Arial, sans-serif;
      background: linear-gradient(135deg, #ff5fa2, #6aff9c);
      color: #222;
      text-align: center;
    }

    header {
      background: #ff1e78;
      color: white;
      padding: 30px;
      box-shadow: 0 5px 10px rgba(0,0,0,0.3);
    }

    h1 {
      font-size: 3.5em;
      margin: 0;
    }

    section {
      padding: 40px 20px;
    }

    .goiaba {
      font-size: 6em;
      animation: flutuar 2s infinite alternate;
    }

    @keyframes flutuar {
      from { transform: translateY(0); }
      to { transform: translateY(-20px); }
    }

    .facts {
      background: white;
      margin: 20px auto;
      max-width: 600px;
      border-radius: 20px;
      padding: 25px;
      box-shadow: 0 10px 20px rgba(0,0,0,0.2);
    }

    button {
      background: #00c853;
      color: white;
      border: none;
      padding: 15px 25px;
      font-size: 1.2em;
      border-radius: 30px;
      cursor: pointer;
      transition: 0.2s;
    }

    button:hover {
      transform: scale(1.1);
      background: #00e676;
    }

    footer {
      background: #111;
      color: #aaa;
      padding: 15px;
      font-size: 0.9em;
    }
  </style>
</head>
<body>

  <header>
    <h1>GOIABA 🍐</h1>
    <p>A fruta. O conceito. O estilo de vida.</p>
  </header>

  <section>
    <div class="goiaba">🍐</div>
    <h2>Por que a goiaba é superior?</h2>

    <div class="facts">
      <p>✅ Combina com doce</p>
      <p>✅ Combina com queijo</p>
      <p>✅ Combina com tudo</p>
      <p>❌ Não combina com haters</p>
    </div>

    <button onclick="alert('VOCÊ FOI ABEENÇOADO PELA GOIABA 🍐✨')">
      Clique para receber energia de goiaba
    </button>
  </section>

  <section>
    <h2>Tipos de Goiaba</h2>
    <p>🍐 Goiaba vermelha (clássica)</p>
    <p>🍐 Goiaba branca (misteriosa)</p>
    <p>🍐 Goiaba do vizinho (a melhor)</p>
  </section>

  <footer>
    Página oficial da Goiaba © 2026<br>
    Apoiada pelo Ministério da Goiabice
  </footer>

</body>
</html>
