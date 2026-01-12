<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Join Telegram</title>

  <style>
    body{
      margin:0;
      font-family: Arial, Helvetica, sans-serif;
      background: linear-gradient(135deg,#000,#1a1a1a);
      color:#fff;
      text-align:center;
      display:flex;
      justify-content:center;
      align-items:center;
      height:100vh;
    }
    .box{
      background:#111;
      padding:30px;
      border-radius:15px;
      width:90%;
      max-width:350px;
      box-shadow:0 0 20px #00ffcc;
    }
    h1{
      color:#00ffcc;
      margin-bottom:10px;
    }
    .timer{
      font-size:40px;
      color:#ff4444;
      margin:15px 0;
    }
    button{
      width:100%;
      padding:15px;
      font-size:18px;
      border:none;
      border-radius:10px;
      background:#0088cc;
      color:white;
      cursor:pointer;
    }
    .note{
      margin-top:15px;
      font-size:13px;
      color:#aaa;
    }
  </style>
</head>

<body>

  <div class="box">
    <h1>PREMIUM OFFICIAL</h1>
    <p>FREE JOINING ENDS IN</p>

    <div class="timer" id="time">60</div>

    <a href="https://t.me/premiumoffical">
      <button>JOIN TELEGRAM</button>
    </a>

    <div class="note">
      Official Premium Signal Channel
    </div>
  </div>

  <script>
    let time = 60;
    setInterval(()=>{
      if(time > 0){
        time--;
        document.getElementById("time").innerText = time;
      }
    },1000);
  </script>

</body>
</html>
