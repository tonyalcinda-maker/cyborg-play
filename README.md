<!DOCTYPE html>
<html lang="pt"><head><meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>CYBORG PLAY</title>
<style>
body{font-family:Arial;margin:0;background:#fff;color:#111}
header{padding:16px;text-align:center}h1{color:#0a8a3a}h1 span{color:#e11}
main{padding:16px;max-width:600px;margin:auto}
input,button{width:100%;padding:14px;margin:6px 0;border-radius:12px;border:1px solid #ccc;box-sizing:border-box}
button{background:#0a8a3a;color:#fff;border:0;font-weight:bold}
.red{background:#e11}.white{background:#fff;color:#111;border:1px solid #ccc}
.card{display:flex;gap:10px;align-items:center;padding:10px 0;border-bottom:1px solid #eee}
.card img{width:110px;border-radius:10px}.card button{width:48px}
iframe{width:100%;aspect-ratio:16/9;border:0;border-radius:12px}
.hide{display:none}.artists{display:flex;gap:8px;overflow:auto}
.artists button{width:auto;white-space:nowrap}
</style></head><body>
<header><h1>CYBORG <span>PLAY</span></h1>
<p>Faça playlist dos teus vídeos favoritos</p></header>
<main>
<section id="login">
<button class="white" id="google">Continuar com Google</button>
<input id="email" type="email" placeholder="E-mail">
<input id="pass" type="password" placeholder="Senha">
<button id="enter">Entrar</button>
<button class="red" id="create">Criar conta nova</button>
<p id="msg"></p></section>

<section id="app" class="hide">
<button class="white" id="logout">Sair</button>
<input id="q" placeholder="Pesquisar no YouTube...">
<button id="search">Pesquisar</button>
<h3>Descobrir Artistas</h3>
<div class="artists" id="artists"></div>
<h3>Colar link do vídeo</h3>
<input id="link" placeholder="Cola o link do YouTube">
<button id="addLink">Adicionar à playlist</button>
<div id="player"></div>
<h3>Resultados</h3><div id="results"></div>
<h3>A minha Playlist</h3><div id="playlist"></div>
</section></main>

<script type="module">
import{initializeApp}from"https://www.gstatic.com/firebasejs/13.5.1/firebase-app.js";
import{getAuth,GoogleAuthProvider,signInWithPopup,signInWithEmailAndPassword,createUserWithEmailAndPassword,onAuthStateChanged,signOut}from"https://www.gstatic.com/firebasejs/13.5.1/firebase-auth.js";

const firebaseConfig={apiKey:"AIzaSyBmk27oQc0dOIfpmiIE0gq_Q5lt99bT4PA",authDomain:"cyborg-play-1f8bd.firebaseapp.com",projectId:"cyborg-play-1f8bd",storageBucket:"cyborg-play-1f8bd.firebasestorage.app",messagingSenderId:"664963710789",appId:"1:664963710789:web:9b4c2b9bbee06b9b74482c"};
const YT_KEY="AIzaSyAwWKc9ZpdE5qHen5wSQSC1q8oa7trqtSA";
const auth=getAuth(initializeApp(firebaseConfig));
const $=id=>document.getElementById(id);
let playlist=JSON.parse(localStorage.getItem("playlist")||"[]");

onAuthStateChanged(auth,u=>{
 $("login").classList.toggle("hide",!!u);
 $("app").classList.toggle("hide",!u);
});
$("google").onclick=()=>signInWithPopup(auth,new GoogleAuthProvider()).catch(e=>msg.textContent=e.message);
$("enter").onclick=()=>signInWithEmailAndPassword(auth,email.value,pass.value).catch(e=>msg.textContent=e.message);
$("create").onclick=()=>createUserWithEmailAndPassword(auth,email.value,pass.value).catch(e=>msg.textContent=e.message);
$("logout").onclick=()=>signOut(auth);

async function searchYouTube(text){
 const r=await fetch(`https://www.googleapis.com/youtube/v3/search?part=snippet&type=video&maxResults=15&q=${encodeURIComponent(text)}&key=${YT_KEY}`);
 const d=await r.json();
 results.innerHTML=(d.items||[]).map(v=>`
 <div class="card"><img src="${v.snippet.thumbnails.medium.url}">
 <div style="flex:1"><b>${v.snippet.title}</b><br>${v.snippet.channelTitle}</div>
 <button onclick="playVideo('${v.id.videoId}')">▶</button>
 <button onclick="addVideo('${v.id.videoId}','${v.snippet.title.replaceAll("'","")}')">+</button></div>`).join("")||"Sem resultados";
}
$("search").onclick=()=>searchYouTube(q.value);

["Mr Bow","Dama do Bling","Stewart Sukuma","Lizha James","Twenty Fingers"].forEach(a=>{
 let b=document.createElement("button");b.textContent=a;
 b.onclick=()=>{q.value=a;searchYouTube(a)};artists.appendChild(b);
});

window.playVideo=id=>player.innerHTML=`<iframe src="https://www.youtube.com/embed/${id}?autoplay=1" allowfullscreen></iframe>`;
window.addVideo=(id,title)=>{playlist.push({id,title});save()};
function save(){localStorage.setItem("playlist",JSON.stringify(playlist));render()}
function render(){playlistEl()}
function playlistEl(){
 $("playlist").innerHTML=playlist.map((v,i)=>`
 <div class="card"><div style="flex:1"><b>${v.title}</b></div>
 <button onclick="playVideo('${v.id}')">▶</button>
 <button class="red" onclick="removeVideo(${i})">×</button></div>`).join("")||"Playlist vazia";
}
window.removeVideo=i=>{playlist.splice(i,1);save()};
$("addLink").onclick=()=>{
 const m=link.value.match(/(?:v=|youtu\.be\/|shorts\/)([\w-]{11})/);
 if(m)addVideo(m[1],"Vídeo do link");else alert("Link inválido");
};
render();
</script></body></html>