<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NewsPulse 2036</title>
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&display=swap" rel="stylesheet">
<style>
body { font-family: 'Orbitron', sans-serif; margin:0; padding:0; background:#0a0a23; color:#00fff0; position:relative;}
header { background:#00002a; color:#00fff0; display:flex; justify-content:space-between; align-items:center; padding:1rem 2rem; position:relative;}
header h1 { font-size:2rem; }
nav button { margin-left:1rem; padding:0.5rem 1rem; border:none; border-radius:6px; cursor:pointer; background:#00fff0; color:#000; font-weight:bold; transition:0.3s;}
nav button:hover { background:#00c8b0; }
#searchBar { margin-left:1rem; padding:0.5rem; border-radius:6px; border:none; font-size:1rem; width:200px; }
#autocompleteList { position:absolute; background:#111; border:1px solid #00fff0; border-radius:6px; max-height:200px; overflow-y:auto; display:none; z-index:1000; top:60px; left:210px; width:200px;}
#mainContent, #maintenance, #searchResults { padding:2rem; min-height:80vh; display:none;}
#mainContent { display:flex; gap:2rem; flex-wrap:wrap; }
.articles { flex:3; display:grid; grid-template-columns:1fr; gap:1.5rem;}
.article { background:#111; padding:1rem; border-radius:12px; box-shadow:0 0 15px #00fff0;}
.article img { width:100%; border-radius:12px; margin-bottom:1rem;}
.article h2 { margin-bottom:0.5rem; color:#00fff0;}
.article p { color:#c0fff0; }
.sidebar { flex:1; background:#001a33; padding:1rem; border-radius:12px; position:sticky; top:2rem; height:max-content;}
.ad img { width:100%; border-radius:12px; margin-bottom:0.5rem; cursor:pointer;}
.ad h3 { margin-bottom:0.5rem;}
.ad ul { list-style:none; padding-left:0; color:#00fff0;}
.ad li { margin-bottom:0.3rem;}
footer { background:#00002a; color:#00c8b0; text-align:center; padding:1rem 2rem; font-size:0.9rem; }
.popup { position:fixed; right:2rem; bottom:2rem; background:#00fff0; color:#000; padding:1rem 1.5rem; border-radius:12px; display:none; z-index:200; cursor:pointer;}
.popup button { background:#000; color:#00fff0; border:none; padding:0.3rem 0.6rem; border-radius:6px; cursor:pointer; margin-left:1rem;}
#maintenance { display:flex; flex-direction:column; justify-content:center; align-items:center; text-align:center;}
#maintenance h1 { font-size:3rem; margin-bottom:1rem; text-shadow:0 0 20px #00fff0;}
#maintenance p { font-size:1.2rem; max-width:700px; line-height:1.5; margin-bottom:1rem;}
#maintenance ul { text-align:left; margin-top:1rem;}
.timer { font-size:2rem; margin-top:1rem; color:#ff3d3d; text-shadow:0 0 15px #ff3d3d;}
.btn { padding:0.7rem 1.5rem; font-size:1.1rem; border:none; border-radius:8px; background:#00fff0; color:#000; cursor:pointer; text-transform:uppercase; transition:0.3s;}
.btn:hover { background:#00c8b0; }
#searchResults { display:flex; flex-direction:column; }
#searchResults h1 { font-size:2rem; margin-bottom:1rem; text-align:center;}
#searchResults .result { background:#111; padding:1rem; border-radius:12px; margin-bottom:1rem; box-shadow:0 0 15px #00fff0;}
#searchResults .result h2 { color:#00fff0; margin-bottom:0.5rem;}
#searchResults .result p { color:#c0fff0; line-height:1.5; }
/* Modal */
.modal { display:none; position:fixed; top:0; left:0; width:100%; height:100%; background:rgba(0,0,0,0.8); justify-content:center; align-items:center; z-index:500;}
.modal .modal-content { background:#111; padding:2rem; border-radius:12px; text-align:center; max-width:500px; width:90%; box-shadow:0 0 20px #00fff0;}
.modal button { margin-top:1rem; }
</style>
</head>
<body>

<header>
<h1>NewsPulse 2036</h1>
<nav>
<button id="btnInicio">Inicio</button>
<input type="text" id="searchBar" placeholder="Buscar..." autocomplete="off">
<div id="autocompleteList"></div>
<button id="btnSearch">Buscar</button>
<button id="btnCuenta">Cuenta</button>
<button id="btnNuevo">Nuevo</button>
</nav>
</header>

<!-- Página principal -->
<div id="mainContent">
<div class="articles">
  <div class="article">
    <img src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&w=800" alt="Economía Digital">
    <h2>Economía: Mercados digitales 2036 rompen récords</h2>
    <p>El ecosistema digital avanzado integra hologramas, blockchain cuántico y criptomonedas híbridas...</p>
  </div>
  <div class="article">
    <img src="https://images.unsplash.com/photo-1581091012184-7c1633aaebc8?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&w=800" alt="Política">
    <h2>Política: Reformas espaciales y alianzas interplanetarias</h2>
    <p>Los tratados internacionales incluyen rutas orbitales y acuerdos de comercio con diversas naciones...</p>
  </div>
</div>
<aside class="sidebar">
<div class="ad" id="adAmerican">
<img src="https://images.unsplash.com/photo-1511919884226-2d3f6b6c88e8?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&w=300" alt="American Airlines">
<h3>American Airlines</h3>
<ul>
<li>México</li><li>Reino Unido</li><li>Italia</li><li>Canadá</li>
<li>Brasil</li><li>República de Corea</li><li>Rusia</li><li>China</li>
<li>Grecia</li><li>Japón</li>
</ul>
</div>
</aside>
</div>

<!-- Resultados de búsqueda -->
<div id="searchResults">
<h1>Resultados de la búsqueda</h1>
<div id="resultsContainer"></div>
<button class="btn" id="btnBackSearch">Volver</button>
</div>

<!-- Mantenimiento -->
<div id="maintenance">
<h1>🛠️ Página en Mantenimiento 🛠️</h1>
<p>Actualmente estamos realizando mejoras futuristas de NewsPulse 2036:</p>
<ul>
<li>- Optimización de contenido holográfico.</li>
<li>- Seguridad cuántica avanzada.</li>
<li>- IA predictiva para noticias personalizadas.</li>
<li>- Servidores orbitales de alta velocidad.</li>
</ul>
<p>Estimamos que volveremos en:</p>
<div class="timer" id="timer">--:--:--</div>
<button class="btn" id="btnBack">Volver al contenido</button>
</div>

<!-- Modal Cuenta -->
<div id="modalCuenta" class="modal">
<div class="modal-content">
<p>Ya tienes una cuenta.<br>¿Deseas volver al inicio?</p>
<button class="btn" id="modalYes">Sí, volver al inicio</button>
<button class="btn" id="modalNo">Cancelar</button>
</div>
</div>

<!-- Modal Nuevo -->
<div id="modalNuevo" class="modal">
<div class="modal-content">
<p>Error: Esta función aún no está disponible.</p>
<button class="btn" id="modalNuevoClose">Cerrar</button>
</div>
</div>

<!-- Modal Anuncio -->
<div id="modalAdError" class="modal">
<div class="modal-content">
<h2>Error de conexión</h2>
<p>No se pudo cargar la oferta de American Airlines. Verifica tu conexión a Internet o inténtalo más tarde. Si el problema persiste, puede que el servidor esté temporalmente fuera de línea o experimentando alta demanda. Gracias por tu paciencia.</p>
<button class="btn" id="modalAdClose">Cerrar</button>
</div>
</div>

<footer>
NewsPulse 2036 ©
</footer>

<div class="popup" id="adPopup">
<span>¡Oferta especial de American Airlines! </span>
</div>

<script>
// Elementos
const mainContent = document.getElementById('mainContent');
const maintenance = document.getElementById('maintenance');
const searchResults = document.getElementById('searchResults');
const resultsContainer = document.getElementById('resultsContainer');
const searchBar = document.getElementById('searchBar');
const autocompleteList = document.getElementById('autocompleteList');
const modalCuenta = document.getElementById('modalCuenta');
const modalNuevo = document.getElementById('modalNuevo');
const modalAdError = document.getElementById('modalAdError');
const adPopup = document.getElementById('adPopup');

// Mostrar principal al inicio
mainContent.style.display='flex';

// Base de datos
const database = {
  "república de corea": `<h2>República de Corea 🇰🇷</h2><p>La República de Corea es una nación soberana y democrática, establecida oficialmente el 12 de agosto de 2028. Es reconocida por la ONU y más de 180 países.</p><p>Capital: Seúl. Ciudades importantes: Piongyang, Busan, Hamyung y Jeju.</p><p>Historia: Participó en la Guerra de Corea en los años 50s, y desde entonces ha desarrollado una economía y tecnología avanzada.</p><p>Cultura: Conocida por su tecnología, música, cine y gastronomía, así como por sus avances en inteligencia artificial y energía sostenible.</p>`,
  "mercados digitales": `<h2>Mercados Digitales 2036</h2><p>Los mercados digitales combinan blockchain cuántico, criptomonedas híbridas y plataformas holográficas avanzadas. La economía global está fuertemente digitalizada.</p>`,
  "khalid al-tamimi": `<h2>Khalid Al-Tamimi 🇮🇶</h2><p>Presidente y dictador de Irak, figura central en los eventos globales de 2030.</p><p>Gobierno: Control militar y vigilancia tecnológica avanzada.</p><p>Conflictos: Participó en la invasión de Israel en 2030, marcando tensiones internacionales.</p><p>Perfil militar: Uso de drones autónomos y unidades cibernéticas.</p><p>Cultura y propaganda: Control sobre medios locales y propaganda digital.</p>`
};
const searchTerms = Object.keys(database);

// Botón Inicio -> mantenimiento
document.getElementById('btnInicio').addEventListener('click', () => {
  mainContent.style.display='none';
  searchResults.style.display='none';
  maintenance.style.display='flex';
});
document.getElementById('btnBack').addEventListener('click', () => {
  maintenance.style.display='none';
  mainContent.style.display='flex';
});

// Popup anuncio
setTimeout(()=>{ adPopup.style.display='block'; },3000);
adPopup.addEventListener('click', ()=>{ modalAdError.style.display='flex'; });

// Búsqueda
document.getElementById('btnSearch').addEventListener('click', () => {
  const query = searchBar.value.toLowerCase().trim();
  resultsContainer.innerHTML='';
  if(database[query]){
    const div = document.createElement('div');
    div.className='result';
    div.innerHTML = database[query];
    resultsContainer.appendChild(div);
  }else{
    const div = document.createElement('div');
    div.className='result';
    div.innerHTML=`<h2>No se encontraron resultados</h2><p>Intenta otra búsqueda o revisa la ortografía.</p>`;
    resultsContainer.appendChild(div);
  }
  mainContent.style.display='none';
  maintenance.style.display='none';
  searchResults.style.display='block';
});
document.getElementById('btnBackSearch').addEventListener('click', () => {
  searchResults.style.display='none';
  mainContent.style.display='flex';
});

// Timer mantenimiento 2 horas
const endTime = new Date().getTime() + 2*60*60*1000;
setInterval(()=>{
  const now = new Date().getTime();
  let distance = endTime - now;
  if(distance<=0){ document.getElementById('timer').innerText="¡Estamos de vuelta!"; return;}
  let h = Math.floor((distance%(24*60*60*1000))/(1000*60*60));
  let m = Math.floor((distance%(60*60*1000))/(1000*60));
  let s = Math.floor((distance%(60*1000))/1000);
  document.getElementById('timer').innerText=`${h.toString().padStart(2,'0')}:${m.toString().padStart(2,'0')}:${s.toString().padStart(2,'0')}`;
},1000);

// Autocompletado
searchBar.addEventListener('input', () => {
  const val = searchBar.value.toLowerCase();
  autocompleteList.innerHTML='';
  if(!val){ autocompleteList.style.display='none'; return; }
  let matches = searchTerms.filter(term => term.includes(val));
  if(matches.length === 0){ autocompleteList.style.display='none'; return; }
  matches.forEach(match => {
    const item = document.createElement('div');
    item.style.padding='0.5rem';
    item.style.cursor='pointer';
    item.style.color='#00fff0';
    item.innerHTML = match;
    item.addEventListener('click', () => {
      searchBar.value = match;
      autocompleteList.style.display='none';
      document.getElementById('btnSearch').click();
    });
    autocompleteList.appendChild(item);
  });
  autocompleteList.style.display='block';
});
document.addEventListener('click', (e)=>{
  if(e.target !== searchBar) autocompleteList.style.display='none';
});

// Modal Cuenta
document.getElementById('btnCuenta').addEventListener('click', () => { modalCuenta.style.display='flex'; });
document.getElementById('modalYes').addEventListener('click', ()=>{ modalCuenta.style.display='none'; searchResults.style.display='none'; maintenance.style.display='none'; mainContent.style.display='flex'; });
document.getElementById('modalNo').addEventListener('click', ()=>{ modalCuenta.style.display='none'; });

// Modal Nuevo
document.getElementById('btnNuevo').addEventListener('click', () => { modalNuevo.style.display='flex'; });
document.getElementById('modalNuevoClose').addEventListener('click', () => { modalNuevo.style.display='none'; });

// Modal Anuncio
document.getElementById('modalAdClose').addEventListener('click', ()=>{ modalAdError.style.display='none'; });
</script>
</body>
</html>
