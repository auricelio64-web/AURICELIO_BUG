# AURICELIO_BUG
Bug_Bounth Simple S



<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#080c17">
  <title>AURICELIO — FERRAMENTAS DE BOLSSO</title>

  <style>
    :root {
      --fundo: #080c17;
      --painel: rgba(15, 23, 42, .88);
      --borda: rgba(130, 160, 255, .19);
      --texto: #edf2ff;
      --suave: #9caac5;
      --azul: #64d7ff;
      --roxo: #a78bfa;
      --verde: #66f0bd;
    }

    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      color: var(--texto);
      background:
        linear-gradient(rgba(8,12,23,.88), rgba(8,12,23,.96)),
        url("URL_DA_SUA_IMAGEM") center / cover fixed,
        var(--fundo);
      font: 16px/1.5 system-ui, sans-serif;
    }

    a { color: inherit; }
    button, input { font: inherit; }
    .wrap { width: min(1120px, 92%); margin: auto; }

    header {
      position: sticky; top: 0; z-index: 5;
      background: rgba(8,12,23,.88);
      border-bottom: 1px solid var(--borda);
      backdrop-filter: blur(14px);
    }
    .topbar {
      min-height: 68px; display: flex; align-items: center;
      justify-content: space-between; gap: 18px;
    }
    .brand {
      font-weight: 900; letter-spacing: .11em; text-decoration: none;
      color: var(--azul);
    }
    nav { display: flex; gap: 8px; flex-wrap: wrap; }
    nav a {
      text-decoration: none; color: var(--suave);
      padding: 9px 11px; border-radius: 10px;
    }
    nav a:hover, nav a:focus { color: white; background: #1b2942; }

    .hero { padding: 58px 0 28px; }
    .tag {
      display: inline-block; color: var(--verde);
      border: 1px solid var(--borda); border-radius: 30px;
      padding: 6px 11px; font-size: 13px;
    }
    h1 { font-size: clamp(35px, 7vw, 64px); line-height: 1.02; margin: 18px 0 12px; }
    .glow { color: var(--azul); text-shadow: 0 0 25px #64d7ff55; }
    .intro { max-width: 680px; color: var(--suave); }

    .searchrow { display: flex; gap: 10px; margin: 24px 0 14px; }
    #search {
      flex: 1; min-width: 0; padding: 14px 16px;
      color: white; background: #10182a; border: 1px solid var(--borda);
      border-radius: 13px; outline: none;
    }
    #search:focus { border-color: var(--azul); }
    .filter {
      display: flex; gap: 8px; overflow-x: auto; padding: 4px 0 12px;
    }
    .filter button {
      flex: 0 0 auto; padding: 9px 13px; border-radius: 22px;
      color: var(--suave); background: #10182a;
      border: 1px solid var(--borda); cursor: pointer;
    }
    .filter button.active { color: #07111d; background: var(--azul); }

    section { padding: 18px 0; scroll-margin-top: 80px; }
    .section-title { display: flex; align-items: center; gap: 10px; }
    .section-title h2 { font-size: 21px; margin: 0 0 12px; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit,minmax(220px,1fr)); gap: 12px; }

    .card {
      min-height: 128px; padding: 16px; display: block;
      text-decoration: none; border: 1px solid var(--borda);
      border-radius: 16px; background: var(--painel);
      transition: .18s ease;
    }
    .card:hover { transform: translateY(-3px); border-color: var(--azul); }
    .card b { display: block; margin-bottom: 6px; }
    .card p { color: var(--suave); margin: 0; font-size: 14px; }
    .arrow { float: right; color: var(--azul); }
    .empty { color: var(--suave); padding: 20px 0; }

    footer {
      margin-top: 25px; padding: 22px 0 36px;
      color: var(--suave); border-top: 1px solid var(--borda); font-size: 13px;
    }

    @media (max-width: 650px) {
      .topbar { align-items: flex-start; padding: 14px 0; flex-direction: column; }
      nav { flex-wrap: nowrap; width: 100%; overflow-x: auto; }
      nav a { white-space: nowrap; }
      .hero { padding-top: 38px; }
      .searchrow { margin-top: 19px; }
    }
  </style>
</head>

<body>
<header>
  <div class="wrap topbar">
    <a class="brand" href="#inicio">AURICELIO — FERRAMENTAS DE BOLSO </a>
    <nav aria-label="Menu principal">
      <a href="#busca-area">Buscar</a>
      <a href="#cotidiano">Cotidiano</a>
      <a href="#privacidade">Privacidade</a>
      <a href="#seguranca">Segurança</a>
    </nav>
  </div>
</header>

<main class="wrap" id="inicio">
  <div class="hero">
    <span class="tag">CENTRAL DE FERRAMENTAS · SEM ROOT</span>
    <h1>Seu mundo digital,<br><span class="glow">num só lugar.</span></h1>
    <p class="intro">
      Atalhos para pesquisa, estudo, privacidade, produtividade e segurança.
      Os cartões abrem os sites oficiais em outra aba.
    </p>
  </div>

  <div id="busca-area">
    <div class="searchrow">
      <input id="search" type="search" placeholder="Buscar ferramenta…" aria-label="Buscar ferramenta">
    </div>
    <div class="filter" id="filters" aria-label="Filtrar ferramentas"></div>
  </div>

  <div id="content"></div>
</main>

<footer class="wrap">
  Os links são atalhos para serviços externos. Confira o endereço antes de inserir dados.
  Para segurança digital, pratique somente em laboratórios ou sistemas com autorização explícita.
</footer>

<script>
const tools = [
  ["Pesquisa","Google","Busca geral na web","https://www.google.com/"],
  ["Pesquisa","Bing","Busca na web e imagens","https://www.bing.com/"],
  ["Pesquisa","DuckDuckGo","Busca com foco em privacidade","https://duckduckgo.com/"],
  ["Pesquisa","Brave Search","Busca independente","https://search.brave.com/"],
  ["Pesquisa","Wikipedia","Enciclopédia colaborativa","https://pt.wikipedia.org/"],

  ["Privacidade","Tor Project","Informações e downloads oficiais do Tor Browser","https://www.torproject.org/download/"],
  ["Privacidade","Proton Mail","E-mail com recursos de privacidade","https://proton.me/mail"],
  ["Privacidade","Bitwarden","Gerenciador de senhas","https://bitwarden.com/"],
  ["Privacidade","Have I Been Pwned","Consultar exposição de e-mail em vazamentos conhecidos","https://haveibeenpwned.com/"],
  ["Privacidade","VirusTotal","Consultar reputação de links e arquivos; não envie arquivos privados","https://www.virustotal.com/"],

  ["Bug Bounty","HackerOne","Programas e divulgação responsável de falhas","https://www.hackerone.com/"],
  ["Bug Bounty","Bugcrowd","Programas de segurança e recompensas","https://www.bugcrowd.com/"],
  ["Bug Bounty","Intigriti","Plataforma de programas autorizados","https://www.intigriti.com/"],
  ["Bug Bounty","YesWeHack","Programas de pesquisa de segurança","https://www.yeswehack.com/"],

  ["Aprender segurança","PortSwigger Academy","Laboratórios gratuitos de segurança web","https://portswigger.net/web-security"],
  ["Aprender segurança","TryHackMe","Trilhas guiadas de cibersegurança","https://tryhackme.com/"],
  ["Aprender segurança","OverTheWire","Desafios educativos de Linux e segurança","https://overthewire.org/wargames/"],
  ["Aprender segurança","OWASP","Projetos e materiais de segurança de aplicações","https://owasp.org/"],

  ["Cotidiano","Google Maps","Mapas e rotas","https://maps.google.com/"],
  ["Cotidiano","Google Tradutor","Tradução online","https://translate.google.com/"],
  ["Cotidiano","Google Keep","Notas e listas","https://keep.google.com/"],
  ["Cotidiano","Google Agenda","Calendário e compromissos","https://calendar.google.com/"],
  ["Cotidiano","Google Drive","Armazenamento e arquivos","https://drive.google.com/"],
  ["Cotidiano","Canva","Design e apresentações","https://www.canva.com/"],
  ["Cotidiano","FAST.com","Teste de velocidade da conexão","https://fast.com/"],
  ["Cotidiano","Suporte Samsung","Ajuda oficial para aparelhos Galaxy","https://www.samsung.com/br/support/"],
  ["Cotidiano","Ajuda do Android","Guias oficiais de Android","https://support.google.com/android/?hl=pt-BR"]
];

const categories = ["Tudo", ...new Set(tools.map(item => item[0]))];
let selected = "Tudo";

const filters = document.querySelector("#filters");
const content = document.querySelector("#content");
const search = document.querySelector("#search");

function drawFilters() {
  filters.innerHTML = categories.map(category =>
    `<button type="button" class="${category === selected ? "active" : ""}" data-category="${category}">${category}</button>`
  ).join("");

  filters.querySelectorAll("button").forEach(button => {
    button.addEventListener("click", () => {
      selected = button.dataset.category;
      drawFilters();
      drawTools();
    });
  });
}

function drawTools() {
  const term = search.value.trim().toLocaleLowerCase("pt-BR");
  const groups = {};

  tools.filter(item =>
    (selected === "Tudo" || item[0] === selected) &&
    item.join(" ").toLocaleLowerCase("pt-BR").includes(term)
  ).forEach(item => (groups[item[0]] ||= []).push(item));

  const html = Object.entries(groups).map(([category, items]) => `
    <section id="${category === "Cotidiano" ? "cotidiano" : category === "Privacidade" ? "privacidade" : category === "Bug Bounty" || category === "Aprender segurança" ? "seguranca" : ""}">
      <div class="section-title"><h2>${category}</h2></div>
      <div class="grid">
        ${items.map(item => `
          <a class="card" href="${item[3]}" target="_blank" rel="noopener noreferrer">
            <span class="arrow">↗</span>
            <b>${item[1]}</b>
            <p>${item[2]}</p>
          </a>
        `).join("")}
      </div>
    </section>
  `).join("");

  content.innerHTML = html || `<p class="empty">Nenhuma ferramenta encontrada.</p>`;
}

search.addEventListener("input", drawTools);
drawFilters();
drawTools();
</script>
</body>
</html>
