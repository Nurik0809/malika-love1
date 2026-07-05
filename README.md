# malika-love1
<!DOCTYPE html>
<html lang="kk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Кешірім ❤️</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,sans-serif;
}

body{
    background:linear-gradient(135deg,#ffd6e7,#ffc0cb);
    overflow:hidden;
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
}

.container{
    text-align:center;
    position:relative;
}

h1{
    font-size:52px;
    color:#222;
    margin-bottom:15px;
}

p{
    font-size:28px;
    margin-bottom:40px;
}

button{
    border:none;
    border-radius:15px;
    cursor:pointer;
    color:white;
    transition:.3s;
    font-weight:bold;
}

#yes{
    background:#19b319;
    font-size:26px;
    padding:18px 45px;
    box-shadow:0 8px 20px rgba(0,0,0,.2);
}

#yes:hover{
    transform:scale(1.05);
}

#no{
    background:#ff2d2d;
    font-size:26px;
    padding:18px 45px;
    position:absolute;
    left:220px;
    top:150px;
    box-shadow:0 8px 20px rgba(0,0,0,.2);
}

.heart{
    position:absolute;
    font-size:30px;
    animation:float 5s linear infinite;
}

@keyframes float{
    from{
        transform:translateY(100vh);
        opacity:1;
    }
    to{
        transform:translateY(-120vh);
        opacity:0;
    }
}
</style>
</head>

<body>

<div class="container">

<h1>❤️ Малика, мені кешірші</h1>
<p>Кешіресің ба?</p>

<button id="yes">Иә 💚</button>
<button id="no">Жоқ ❤️</button>

</div>

<script>

const yes=document.getElementById("yes");
const no=document.getElementById("no");

let yesSize=26;
let attempts=0;

function moveNo(){

    attempts++;

    const maxX=window.innerWidth-no.offsetWidth;
    const maxY=window.innerHeight-no.offsetHeight;

    no.style.left=Math.random()*maxX+"px";
    no.style.top=Math.random()*maxY+"px";

    yesSize+=4;

    yes.style.fontSize=yesSize+"px";
    yes.style.padding=(18+attempts*2)+"px "+(45+attempts*4)+"px";

    if(attempts>10){
        yes.style.position="fixed";
        yes.style.left="50%";
        yes.style.top="50%";
        yes.style.transform="translate(-50%,-50%)";
        yes.style.width="90vw";
        yes.style.height="120px";
        yes.style.fontSize="48px";
    }
}

no.addEventListener("mouseover",moveNo);

no.addEventListener("touchstart",function(e){
    e.preventDefault();
    moveNo();
});

yes.onclick=function(){

document.body.innerHTML=`
<div style="
height:100vh;
display:flex;
justify-content:center;
align-items:center;
flex-direction:column;
background:#ffd6e7;
text-align:center;
font-family:Arial;
">

<h1 style="font-size:70px;">🥰❤️</h1>

<h2 style="font-size:45px;margin:20px;">
Рахмет ❤️
</h2>

<p style="font-size:28px;">
Мен сені қатты жақсы көремін 🌹
</p>

</div>
`;

}

function createHeart(){

const heart=document.createElement("div");

heart.className="heart";

heart.innerHTML="❤️";

heart.style.left=Math.random()*100+"vw";

heart.style.fontSize=(20+Math.random()*30)+"px";

heart.style.animationDuration=(3+Math.random()*4)+"s";

document.body.appendChild(heart);

setTimeout(()=>{
heart.remove();
},7000);

}

setInterval(createHeart,300);

</script>

</body>
</html>