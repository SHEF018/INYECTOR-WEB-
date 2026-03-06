<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Generador De Sensibilidad - VICENTE SANCHEZ</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{--primary:#ff3c00;--secondary:#222;--txt-color:#f0f0f0;--shadow:rgba(0,0,0,0.6);--bg1:#0f0c29;--bg2:#302b63;--bg3:#24243e}
*{box-sizing:border-box;margin:0;padding:0;font-family:'Poppins',sans-serif}
html,body{height:100%;width:100%;margin:0;padding:0}
body{display:flex;justify-content:center;align-items:center;background:linear-gradient(-45deg,var(--bg1),var(--bg2),var(--bg3),var(--bg1));background-size:400% 400%;animation:bgAnimation 15s ease infinite;color:var(--txt-color)}
@keyframes bgAnimation{0%{background-position:0% 50%}50%{background-position:100% 50%}100%{background-position:0% 50%}}
#particleCanvas{position:fixed;top:0;left:0;width:100%;height:100%;z-index:0;}
.container{position:relative;z-index:1;width:95%;max-width:850px;background:rgba(0,0,0,0.35);padding:1.5vw;border-radius:20px;box-shadow:0 6px 25px var(--shadow);display:flex;flex-direction:column;gap:1vw;font-size:1em}
.hidden{display:none}
h1{text-align:center;font-size:3.5vw;text-shadow:2px 2px 6px var(--shadow)}
label{font-weight:600;font-size:2vw}
input,select,textarea,button{width:100%;padding:1.5vw;margin-top:0.5vw;border-radius:12px;border:none;background:var(--secondary);color:var(--txt-color);font-size:2vw;box-shadow:3px 3px 12px var(--shadow),-2px -2px 10px rgba(255,255,255,0.05);transition:0.3s}
input:focus,select:focus,textarea:focus{outline:none;box-shadow:0 0 14px var(--primary)}
button{cursor:pointer;font-weight:600;background:var(--primary);color:#fff;text-transform:uppercase;letter-spacing:1px;transition:0.3s}
button:hover{background:#ff5722;box-shadow:0 0 20px var(--primary)}
textarea{resize:none;height:40vh;margin-bottom:1vw;background:rgba(255,255,255,0.05);font-size:2vw;padding:1.5vw}
#btnCopiar{margin-top:1vw;font-size:2vw;padding:2vw}
#loginCreditos,#creditos{text-align:center;margin-top:1.5vw;font-size:1.8vw;opacity:0.8}
.slider-wrapper{display:flex;align-items:center;gap:0.5vw;margin-bottom:1vw}
.slider-wrapper button{width:8vw;font-size:2vw;font-weight:600;border-radius:8px;border:none;background:var(--primary);color:#fff;cursor:pointer;transition:0.3s}
.slider-wrapper button:hover{background:#ff5722}
.slider-wrapper input[type=range]{flex:1}
.slider-value{width:6vw;text-align:center;font-weight:600}
</style>
</head>
<body>

<canvas id="particleCanvas"></canvas>

<div class="container" id="loginDiv">
<h1 id="loginTitulo"></h1>
<label for="userInput">Ingrese su usuario:</label>
<input id="userInput" placeholder="Nombre de usuario" />
<button id="btnValidar">Entrar</button>
<div id="loginCreditos"></div>
</div>

<div class="container hidden" id="appContent">
<h1 id="titulo"></h1>

<label for="idioma">Idioma:</label>
<select id="idioma">
<option value="es">Español</option>
<option value="en">Inglés</option>
<option value="pt">Portugués</option>
</select>

<label for="marca" id="labelMarca">Modelo del celular:</label>
<input id="marca" placeholder="Ej: Samsung A52" />

<label for="nivel" id="labelNivel">Nivel de sensibilidad:</label>
<select id="nivel">
<option value="baja">Sensibilidad Baja</option>
<option value="media">Sensibilidad Media</option>
<option value="alta">Sensibilidad Alta</option>
</select>

<div class="slider-wrapper">
  <button type="button" id="dpiMinus">−</button>
  <input type="range" id="dpiSlider" min="360" max="1114" value="500">
  <span class="slider-value" id="dpiValue">500</span>
  <button type="button" id="dpiPlus">+</button>
</div>

<div class="slider-wrapper">
  <button type="button" id="fireMinus">−</button>
  <input type="range" id="fireSlider" min="20" max="70" value="35">
  <span class="slider-value" id="fireValue">35</span>
  <button type="button" id="firePlus">+</button>
</div>

<button id="btnGenerar">Generar Sensibilidad</button>

<h3 id="resultadoTitulo"></h3>
<textarea id="resultado" readonly></textarea>
<button id="btnCopiar"></button>

<div id="creditos"></div>
</div>

<script>
// Codificación de títulos
const TITULOS_ENCODED = {
    es1:"🎯 GENERADOR DE SENSIBILIDADES PREMIUM",
    creditos:"🛡 ESTÁ APP FUE DESARROLLADA POR @SENSIXIT.OFICIAL 🛡",
    es2:"🎯 GENERADOR DE SENSIBILIDADES PREMIUM",
    en:"🎯 PREMIUM SENSITIVITY GENERADOR",
    pt:"🎯 GERADOR DE SENSIBILIDADES PREMIUM"
};

const TITULOS = {
    login:TITULOS_ENCODED.es1,
    creditos:TITULOS_ENCODED.creditos,
    es:TITULOS_ENCODED.es2,
    en:TITULOS_ENCODED.en,
    pt:TITULOS_ENCODED.pt
};

// **Usuario válido**
// Solo cambia el nombre aquí cuando quieras poner otro usuario
const validUser = "Daniel701";

// Elementos DOM
const loginDiv = document.getElementById("loginDiv"),
      loginTitulo = document.getElementById("loginTitulo"),
      loginCreditos = document.getElementById("loginCreditos"),
      appContent = document.getElementById("appContent"),
      titulo = document.getElementById("titulo"),
      btnValidar = document.getElementById("btnValidar"),
      userInput = document.getElementById("userInput"),
      creditos = document.getElementById("creditos"),
      idiomaSelect = document.getElementById("idioma");

loginTitulo.textContent = TITULOS.login;
loginCreditos.textContent = TITULOS.creditos;

// Textos para idiomas
const textos = {
  es:{titulo:TITULOS.es,labelMarca:"Modelo del celular:",placeholderMarca:"Ej: Samsung A52",labelNivel:"Nivel de sensibilidad:",nivel:["Sensibilidad Baja","Sensibilidad Media","Sensibilidad Alta"],btnGenerar:"Generar Sensibilidad",resultadoTitulo:"Resultado:",error:"Por favor ingresa la marca del celular.",sensibilidad:"🔧 Sensibilidades",general:"General",red:"Punto Rojo",x2:"Mira x2",x4:"Mira x4",awm:"AWM",dpi:"DPI",puntero:"Velocidad del puntero",boton:"Botón de disparo",nivelTexto:"Nivel",copiar:"Copiar al portapapeles",creditos:TITULOS.creditos},
  en:{titulo:TITULOS.en,labelMarca:"Device model:",placeholderMarca:"Eg: Samsung A52",labelNivel:"Sensitivity level:",nivel:["Low Sensitivity","Medium Sensitivity","High Sensitivity"],btnGenerar:"Generate Sensitivity",resultadoTitulo:"Result:",error:"Please enter the device brand.",sensibilidad:"🔧 Sensitivities",general:"General",red:"Red Dot",x2:"2x Scope",x4:"4x Scope",awm:"AWM",dpi:"DPI",puntero:"Pointer speed",boton:"Fire button",nivelTexto:"Level",copiar:"Copy to clipboard",creditos:TITULOS.creditos},
  pt:{titulo:TITULOS.pt,labelMarca:"Modelo do dispositivo:",placeholderMarca:"Ex: Samsung A52",labelNivel:"Nível de sensibilidade:",nivel:["Sensibilidade Baixa","Sensibilidade Média","Sensibilidade Alta"],btnGenerar:"Gerar Sensibilidade",resultadoTitulo:"Resultado:",error:"Por favor, insira a marca do dispositivo.",sensibilidad:"🔧 Sensibilidades",general:"Geral",red:"Ponto Vermelho",x2:"Mira x2",x4:"4x Scope",awm:"AWM",dpi:"DPI",puntero:"Velocidade do ponteiro",boton:"Botão de disparo",nivelTexto:"Nível",copiar:"Copiar para área de transferência",creditos:TITULOS.creditos}
};

// Actualizar idioma
function actualizarIdioma(){
  const t=textos[idiomaSelect.value];
  titulo.textContent = t.titulo;
  document.getElementById('labelMarca').textContent = t.labelMarca;
  document.getElementById('marca').placeholder = t.placeholderMarca;
  document.getElementById('labelNivel').textContent = t.labelNivel;
  const nivelSel=document.getElementById('nivel');
  nivelSel.options[0].text = t.nivel[0];
  nivelSel.options[1].text = t.nivel[1];
  nivelSel.options[2].text = t.nivel[2];
  document.getElementById('btnGenerar').textContent = t.btnGenerar;
  document.getElementById('resultadoTitulo').textContent = t.resultadoTitulo;
  document.getElementById('btnCopiar').textContent = t.copiar;
  creditos.textContent = t.creditos;
}

// Login
btnValidar.addEventListener("click", () => {
    const user = userInput.value.trim();
    if(user === validUser){
        loginDiv.classList.add("hidden");
        appContent.classList.remove("hidden");
        alert("Usuario válido ✅ ¡Bienvenido, " + user + "!");
        actualizarIdioma();
    } else {
        alert("Usuario inválido ❌ No puede usar la app.");
    }
});

// Generar sensibilidad
function velocidadPuntero(s){
    const o=["Mínimo","Mitad","Máximo"];
    if(s<80) return o[Math.floor(Math.random()*2)];
    if(s<140) return o[Math.floor(Math.random()*3)];
    return o[1+Math.floor(Math.random()*2)];
}

function generarResultado(){
    const marca=document.getElementById('marca').value.trim();
    if(!marca) return;
    const nivelSel=document.getElementById('nivel').value;
    const t=textos[idiomaSelect.value];
    const sensRanges={
        baja:{gen:[90,120],red:[80,110],x2:[70,100],x4:[60,90],awm:[50,80]},
        media:{gen:[120,160],red:[110,150],x2:[100,140],x4:[90,130],awm:[80,120]},
        alta:{gen:[160,200],red:[150,200],x2:[140,190],x4:[130,180],awm:[120,170]}
    };
    const r=sensRanges[nivelSel];
    const rand=(min,max)=>Math.floor(Math.random()*(max-min+1))+min;
    const general=rand(...r.gen);
    let resultado=`📱 ${t.nivelTexto}: ${marca}\n🎚 ${t.nivelTexto}: ${nivelSel.toUpperCase()}\n\n${t.sensibilidad}:\n- ${t.general}: ${general}\n- ${t.red}: ${rand(...r.red)}\n- ${t.x2}: ${rand(...r.x2)}\n- ${t.x4}: ${rand(...r.x4)}\n- ${t.awm}: ${rand(...r.awm)}\n`;
    const isIphone=marca.toLowerCase().includes("iphone");
    if(!isIphone){
        const dpi=document.getElementById('dpiSlider').value;
        resultado+=`- ${t.dpi}: ${dpi}\n${t.puntero}: ${velocidadPuntero(general)}\n`;
    }
    const fire=document.getElementById('fireSlider').value;
    resultado+=`🎯 ${t.boton}: ${fire}%`;
    document.getElementById('resultado').value=resultado;
}

// Botones generar y copiar
document.getElementById('btnGenerar').addEventListener('click',generarResultado);
document.getElementById('btnCopiar').addEventListener('click',()=>{
    const res=document.getElementById('resultado');
    if(!res.value) return;
    res.select();
    document.execCommand('copy');
    alert("¡Copiado al portapapeles!");
});

// Idioma
idiomaSelect.addEventListener('change',()=>{
    actualizarIdioma();
    generarResultado();
});

// Sliders
const dpiSlider=document.getElementById('dpiSlider'),
      fireSlider=document.getElementById('fireSlider'),
      dpiValue=document.getElementById('dpiValue'),
      fireValue=document.getElementById('fireValue');

function actualizarValores(){
    dpiValue.textContent=dpiSlider.value;
    fireValue.textContent=fireSlider.value;
    generarResultado();
}

document.getElementById('dpiMinus').addEventListener('click',()=>{
    dpiSlider.value=parseInt(dpiSlider.value)-1;
    actualizarValores();
});
document.getElementById('dpiPlus').addEventListener('click',()=>{
    dpiSlider.value=parseInt(dpiSlider.value)+1;
    actualizarValores();
});
document.getElementById('fireMinus').addEventListener('click',()=>{
    fireSlider.value=parseInt(fireSlider.value)-1;
    actualizarValores();
});
document.getElementById('firePlus').addEventListener('click',()=>{
    fireSlider.value=parseInt(fireSlider.value)+1;
    actualizarValores();
});

dpiSlider.addEventListener('input',actualizarValores);
fireSlider.addEventListener('input',actualizarValores);
actualizarValores();

// Partículas futuristas
const canvas=document.getElementById('particleCanvas');
const ctx=canvas.getContext('2d');
let particles=[], width=canvas.width=window.innerWidth, height=canvas.height=window.innerHeight;

function initParticles(num){
    particles=[];
    for(let i=0;i<num;i++){
        particles.push({x:Math.random()*width,y:Math.random()*height,vx:(Math.random()-0.5)*0.7,vy:(Math.random()-0.5)*0.7,size:Math.random()*3+1});
    }
}

function drawParticles(){
    ctx.clearRect(0,0,width,height);
    particles.forEach(p=>{
        ctx.beginPath();
        ctx.arc(p.x,p.y,p.size,0,Math.PI*2);
        ctx.fillStyle='rgba(0,255,255,0.8)';
        ctx.fill();
    });
    for(let i=0;i<particles.length;i++){
        for(let j=i+1;j<particles.length;j++){
            const dx=particles[i].x-particles[j].x, dy=particles[i].y-particles[j].y, dist=Math.sqrt(dx*dx+dy*dy);
            if(dist<120){
                ctx.beginPath();
                ctx.strokeStyle=`rgba(0,255,255,${1-dist/120})`;
                ctx.lineWidth=1;
                ctx.moveTo(particles[i].x,particles[i].y);
                ctx.lineTo(particles[j].x,particles[j].y);
                ctx.stroke();
            }
        }
    }
    particles.forEach(p=>{
        p.x+=p.vx; p.y+=p.vy;
        if(p.x<0||p.x>width)p.vx*=-1;
        if(p.y<0||p.y>height)p.vy*=-1;
    });
    requestAnimationFrame(drawParticles);
}

window.addEventListener('resize',()=>{
    width=canvas.width=window.innerWidth;
    height=canvas.height=window.innerHeight;
    initParticles(100);
});

initParticles(100);
drawParticles();
</script>
</body>
</html>

