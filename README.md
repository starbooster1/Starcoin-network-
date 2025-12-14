# Starcoin-network-
Mining daily and earning money 💲 from coin 
<!DOCTYPE html>
<html lang="rw">
<head>
  <meta charset="UTF-8" />
  <title>Star Coin Network</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <style>
    body{margin:0;font-family:Arial,Helvetica,sans-serif;background:#f4f6fb;color:#222}
    header{background:#1e40af;color:#fff;padding:12px 16px;display:flex;align-items:center;justify-content:space-between}
    .menu-btn{font-size:22px;cursor:pointer}
    .coins{font-weight:bold}
    .container{padding:16px}
    .card{background:#fff;border-radius:12px;padding:14px;margin-bottom:14px;box-shadow:0 4px 10px rgba(0,0,0,.08)}
    .row{display:flex;gap:12px;flex-wrap:wrap}
    .col{flex:1;min-width:160px}
    button{padding:12px 16px;border:none;border-radius:10px;cursor:pointer;font-weight:bold}
    .btn-primary{background:#1e40af;color:#fff}
    .btn-secondary{background:#e5e7eb}
    .btn-success{background:#16a34a;color:#fff}
    .rate{font-size:14px;color:#555}
    .sidebar{position:fixed;top:0;left:-100%;width:85%;height:100%;background:#fff;box-shadow:4px 0 12px rgba(0,0,0,.2);padding:16px;transition:.3s;overflow:auto;z-index:10}
    .sidebar.open{left:0}
    .close{text-align:right;font-size:20px;cursor:pointer}
    input,textarea{width:100%;padding:10px;margin-top:6px;margin-bottom:10px;border-radius:8px;border:1px solid #ccc}
    h3{margin-top:0}
    .small{font-size:12px;color:#666}
  </style>
</head>
<body>

<header>
  <div class="menu-btn" onclick="toggleSidebar()">☰</div>
  <div class="coins">STC: <span id="coinBalance">0.000000</span></div>
</header>

<!-- SIDEBAR -->
<div class="sidebar" id="sidebar">
  <div class="close" onclick="toggleSidebar()">✖</div>

  <div class="card">
    <h3>Mainnet Check List</h3>
    <label><input type="checkbox" id="policy"/> Nemeye policy za Star Coin Network</label><br/><br/>
    <button class="btn-secondary" onclick="createWallet()">Create Wallet</button>
    <p class="small" id="walletWords"></p>
    <button class="btn-primary" onclick="connectWallet()">Connect Wallet</button>
  </div>

  <div class="card">
    <h3>KYC Check List</h3>
    <input placeholder="Amazina yombi" id="kyc_name" />
    <input placeholder="ID Number" id="kyc_id" />
    <input placeholder="Phone" id="kyc_phone" />
    <input placeholder="Email" id="kyc_email" />
    <input placeholder="Passport" id="kyc_passport" />
    <input placeholder="ID Photo (URL)" />
    <input placeholder="Liveness Verification (OK)" />
    <button class="btn-success" onclick="submitKYC()">Submit KYC</button>
  </div>

  <div class="card">
    <h3>Profile</h3>
    <input placeholder="Full Name" id="fullName" />
    <input placeholder="Username" id="username" />
    <input type="password" placeholder="Password" id="password" />
    <button class="btn-primary" onclick="saveProfile()">Create / Update Account</button>
    <button class="btn-secondary" onclick="logout()">Logout</button>
    <p class="small" id="profileStatus"></p>
  </div>

  <div class="card">
    <h3>Balances</h3>
    <p>Unverified: <span id="unverified">0</span> STC</p>
    <p>Verified: <span id="verified">0</span> STC</p>
    <p>Transferable: <span id="transferable">0</span> STC</p>
  </div>
</div>

<!-- MAIN -->
<div class="container">
  <div class="row">
    <div class="col">
      <div class="card">
        <h3>Announcement</h3>
        <p id="announcement">Murakaza neza kuri Star Coin Network 🚀</p>
      </div>
    </div>

    <div class="col">
      <div class="card">
        <h3>Security Cycle</h3>
        <p id="security">Active</p>
      </div>
    </div>
  </div>

  <div class="card">
    <h3>Mining</h3>
    <p class="rate">Mining rate: 0.000912340 STC / second</p>
    <button class="btn-success" onclick="startMining()">Start Mining (24h)</button>
    <p class="small" id="miningStatus"></p>
  </div>

  <div class="card">
    <h3>Mining Rate Boost</h3>
    <p>Invite reward: 1.094 STC / referral</p>
    <button class="btn-primary" onclick="invite()">Invite Friend</button>
    <p class="small" id="inviteCount">Invites: 0</p>
  </div>
</div>

<script>
  const RATE = 0.000912340;

  function toggleSidebar(){
    document.getElementById('sidebar').classList.toggle('open');
  }

  function getData(key, def){
    return JSON.parse(localStorage.getItem(key)) ?? def;
  }

  function setData(key,val){
    localStorage.setItem(key,JSON.stringify(val));
  }

  function updateHeader(){
    document.getElementById('coinBalance').innerText = getData('coins',0).toFixed(6);
  }

  function startMining(){
    let last = getData('lastMining',0);
    let now = Date.now();
    if(now - last < 24*60*60*1000){
      document.getElementById('miningStatus').innerText = 'Wamaze gutangira mining uyu munsi';
      return;
    }
    setData('lastMining',now);
    document.getElementById('miningStatus').innerText = 'Mining yatangiye...';

    let start = now;
    let interval = setInterval(()=>{
      let elapsed = (Date.now()-start)/1000;
      if(elapsed>=86400){clearInterval(interval);return;}
      let coins = getData('coins',0);
      coins += RATE;
      setData('coins',coins);
      setData('unverified', getData('unverified',0)+RATE);
      updateHeader();
    },1000);
  }

  function invite(){
    let invites = getData('invites',0)+1;
    setData('invites',invites);
    let coins = getData('coins',0)+1.094;
    setData('coins',coins);
    setData('unverified', getData('unverified',0)+1.094);
    document.getElementById('inviteCount').innerText = 'Invites: '+invites;
    updateHeader();
  }

  function createWallet(){
    let words = [];
    let sample = ['star','coin','network','secure','wallet','block','chain','trust','verify','node'];
    for(let i=0;i<30;i++) words.push(sample[Math.floor(Math.random()*sample.length)]);
    setData('wallet',words);
    document.getElementById('walletWords').innerText = 'Passphrase: '+words.join(' ');
  }

  function connectWallet(){
    alert('Wallet yahujwe na Star Coin Network');
  }

  function submitKYC(){
    setData('kyc',true);
    let verified = getData('unverified',0);
    setData('verified', getData('verified',0)+verified);
    setData('transferable', getData('transferable',0)+verified);
    setData('unverified',0);
    refreshBalances();
    alert('KYC yemejwe');
  }

  function saveProfile(){
    setData('profile',{
      name:fullName.value,
      user:username.value
    });
    profileStatus.innerText = 'Account yabitswe neza';
  }

  function logout(){
    alert('Logged out');
  }

  function refreshBalances(){
    document.getElementById('unverified').innerText = getData('unverified',0).toFixed(4);
    document.getElementById('verified').innerText = getData('verified',0).toFixed(4);
    document.getElementById('transferable').innerText = getData('transferable',0).toFixed(4);
  }

  updateHeader();
  refreshBalances();
  document.getElementById('inviteCount').innerText = 'Invites: '+getData('invites',0);
</script>
</body>
</html>

<!-- NOTE: Option 3 selected -> This web app is ready to be wrapped into an Android APK using WebView. See instructions below. -->

