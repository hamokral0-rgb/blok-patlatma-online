<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Blok Patlatma Online</title>
<style>
body{margin:0;background:#101522;color:white;font-family:Arial;text-align:center;padding:18px}
button,input{padding:13px;margin:5px;border:0;border-radius:10px;font-size:16px}
button{background:#20c878;color:#07140e;font-weight:bold}
input{background:#252f42;color:white;width:80%;max-width:260px}
#game{display:grid;grid-template-columns:repeat(8,1fr);gap:4px;max-width:340px;margin:20px auto}
.cell{aspect-ratio:1;background:#27364d;border-radius:5px}
.cell.on{background:#20c878}
#players{background:#202b3e;padding:12px;border-radius:12px}
</style>
</head>
<body>
<h1>🟩 Blok Patlatma</h1>
<div id="login"><button onclick="login()">Google ile giriş yap</button></div>
<div id="menu" hidden>
<input id="playerName" placeholder="Oyuncu adın"><br>
<button onclick="createRoom()">Oda oluştur</button><br>
<input id="roomCode" placeholder="6 haneli oda kodu">
<button onclick="joinRoom()">Odaya katıl</button>
</div>
<div id="room" hidden>
<h2>Oda kodu: <span id="code"></span></h2>
<h3>Skor: <span id="score">0</span></h3>
<div id="players"></div>
<div id="game"></div>
<button onclick="leaveRoom()">Odadan ayrıl</button>
</div>
<script type="module">
import {initializeApp} from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
import {getAuth,GoogleAuthProvider,signInWithPopup} from "https://www.gstatic.com/firebasejs/10.12.2/firebase-auth.js";
import {getFirestore,doc,setDoc,getDoc,updateDoc,deleteDoc,collection,onSnapshot} from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";

const firebaseConfig={
 apiKey:"AIzaSyAB4KMV3HFzZA-_4TtdsZpEBRw3qq2UTls",
 authDomain:"blok-patlatma-online-de8b3.firebaseapp.com",
 projectId:"blok-patlatma-online-de8b3",
 storageBucket:"blok-patlatma-online-de8b3.firebasestorage.app",
 messagingSenderId:"137549702118",
 appId:"1:137549702118:web:656b4184f7928fa8b16c27",
 measurementId:"G-55Y43CSWLB"
};

const app=initializeApp(firebaseConfig);
const auth=getAuth(app);
const db=getFirestore(app);
let user=null,roomId=null,owner=false,score=0,stopPlayers=null,stopRoom=null;

window.login=async()=>{
 try{
  const result=await signInWithPopup(auth,new GoogleAuthProvider());
  user=result.user;
  document.getElementById("login").hidden=true;
  document.getElementById("menu").hidden=false;
 }catch(e){alert("Giriş hatası: "+e.message);}
};

function playerName(){
 return document.getElementById("playerName").value.trim()||"Oyuncu";
}

window.createRoom=async()=>{
 if(!user)return alert("Önce giriş yap!");
 roomId=String(Math.floor(100000+Math.random()*900000));
 owner=true;
 const now=Date.now();
 try{
  await setDoc(doc(db,"rooms",roomId),{
   code:roomId,ownerUid:user.uid,ownerName:playerName(),
   status:"open",createdAt:now,heartbeatAt:now,expiresAt:now+120000
  });
  await enterRoom();
 }catch(e){alert("Oda oluşturulamadı: "+e.message);}
};

window.joinRoom=async()=>{
 if(!user)return alert("Önce giriş yap!");
 roomId=document.getElementById("roomCode").value.trim();
 owner=false;
 try{
  const snap=await getDoc(doc(db,"rooms",roomId));
  if(!snap.exists()||snap.data().status!=="open")return alert("Oda bulunamadı veya kapalı!");
  await enterRoom();
 }catch(e){alert("Katılma hatası: "+e.message);}
};

async function enterRoom(){
 await setDoc(doc(db,"rooms",roomId,"players",user.uid),{
  uid:user.uid,name:playerName(),score:0,joinedAt:Date.now(),lastSeen:Date.now()
 });
 document.getElementById("menu").hidden=true;
 document.getElementById("room").hidden=false;
 document.getElementById("code").textContent=roomId;
 makeBoard();
 stopPlayers=onSnapshot(collection(db,"rooms",roomId,"players"),snap=>{
  let html="";
  snap.forEach(p=>{
   const d=p.data();
   html+=`<p>${escapeHTML(d.name)} — ${d.score} puan</p>`;
  });
  document.getElementById("players").innerHTML=html;
 });
 stopRoom=onSnapshot(doc(db,"rooms",roomId),snap=>{
  if(!snap.exists()||snap.data().status!=="open"){
   alert("Oda kapandı!");
   location.reload();
  }
 });
}

function escapeHTML(s){
 return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
}

function makeBoard(){
 const game=document.getElementById("game");
 game.innerHTML="";
 for(let i=0;i<64;i++){
  const cell=document.createElement("div");
  cell.className="cell";
  cell.onclick=async()=>{
   if(cell.classList.contains("on"))return;
   cell.classList.add("on");
   score+=10;
   document.getElementById("score").textContent=score;
   try{
    await updateDoc(doc(db,"rooms",roomId,"players",user.uid),{score,lastSeen:Date.now()});
   }catch(e){console.log(e);}
  };
  game.appendChild(cell);
 }
}

window.leaveRoom=async()=>{
 try{
  if(owner){
   await updateDoc(doc(db,"rooms",roomId),{status:"closed",closedAt:Date.now()});
  }else{
   await deleteDoc(doc(db,"rooms",roomId,"players",user.uid));
  }
 }catch(e){console.log(e);}
 if(stopPlayers)stopPlayers();
 if(stopRoom)stopRoom();
 location.reload();
};
</script>
</body>
</html>
