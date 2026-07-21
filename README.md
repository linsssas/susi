[invite (2).html](https://github.com/user-attachments/files/30225327/invite.2.html)
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Приглашение 💕</title>
<style>
  :root{
    --pink-bg: #ffe6f0;
    --pink-mid: #ffb6d5;
    --pink-deep: #ff8fc0;
    --pink-dark: #e6579e;
    --white: #fffdfd;
    --text: #7a3b57;
    --gold: #ffd166;
  }

  *{ box-sizing: border-box; }

  body{
    margin:0;
    min-height:100vh;
    background: radial-gradient(circle at 20% 10%, #fff0f7 0%, var(--pink-bg) 45%, var(--pink-mid) 100%);
    font-family: 'Comic Sans MS', 'Segoe UI', sans-serif;
    display:flex;
    align-items:center;
    justify-content:center;
    overflow-x:hidden;
    padding: 20px;
  }

  .stars{
    position:fixed;
    inset:0;
    pointer-events:none;
    z-index:0;
  }

  .heart-float{
    position:fixed;
    bottom:-40px;
    font-size: 22px;
    opacity:0.8;
    animation: floatUp linear infinite;
    z-index:0;
  }

  @keyframes floatUp{
    0%{ transform: translateY(0) rotate(0deg); opacity:0.9;}
    100%{ transform: translateY(-110vh) rotate(360deg); opacity:0;}
  }

  .card{
    position:relative;
    z-index:1;
    background: var(--white);
    border-radius: 34px;
    max-width: 480px;
    width:100%;
    padding: 36px 28px 30px;
    text-align:center;
    box-shadow: 0 20px 50px rgba(230,87,158,0.25), 0 0 0 6px var(--pink-mid), 0 0 0 10px var(--white);
    animation: pop 0.6s cubic-bezier(.34,1.56,.64,1);
  }

  @keyframes pop{
    0%{ transform: scale(0.7); opacity:0; }
    100%{ transform: scale(1); opacity:1; }
  }

  .bow{
    width: 70px;
    margin: -70px auto 6px;
    display:block;
    filter: drop-shadow(0 6px 8px rgba(230,87,158,0.35));
  }

  .kitty{
    width: 120px;
    margin: 0 auto 6px;
    display:block;
  }

  h1{
    font-size: 26px;
    color: var(--pink-dark);
    margin: 6px 0 4px;
    text-shadow: 1px 1px 0 #fff;
  }

  .subtitle{
    color: var(--text);
    font-size: 15px;
    margin-bottom: 22px;
    line-height:1.5;
  }

  .name-highlight{
    color: var(--pink-dark);
    font-weight:bold;
  }

  .quest-view{
    animation: pop 0.5s cubic-bezier(.34,1.56,.64,1);
  }

  .quest-view.hide{
    display:none;
  }

  .quest-dots{
    display:flex;
    justify-content:center;
    gap:8px;
    margin-bottom:18px;
  }

  .quest-dot{
    width:9px;
    height:9px;
    border-radius:50%;
    background: var(--pink-mid);
    transition: all 0.3s ease;
  }

  .quest-dot.active{
    background: var(--pink-dark);
    transform: scale(1.3);
  }

  .quest-dot.done{
    background: var(--gold);
  }

  .quest-step{
    display:none;
  }

  .quest-step.active{
    display:block;
    animation: pop 0.4s ease;
  }

  .heart-grid{
    display:grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 10px;
    margin: 18px 0;
  }

  .heart-tile{
    background: #fff0f7;
    border: 3px solid var(--pink-mid);
    border-radius: 16px;
    padding: 16px 0;
    font-size: 28px;
    cursor:pointer;
    transition: all 0.2s ease;
  }

  .heart-tile:hover{
    transform: scale(1.08);
    border-color: var(--pink-deep);
  }

  .heart-tile.wrong{
    animation: shake 0.4s ease;
  }

  @keyframes shake{
    0%,100%{ transform: translateX(0); }
    25%{ transform: translateX(-6px); }
    75%{ transform: translateX(6px); }
  }

  .quest-hint{
    min-height: 20px;
    color: var(--pink-dark);
    font-size: 14px;
    font-weight:bold;
    margin-bottom: 6px;
  }

  .bow-progress-wrap{
    margin: 18px 0;
  }

  .bow-progress-track{
    width:100%;
    height:16px;
    background:#fff0f7;
    border: 2px solid var(--pink-mid);
    border-radius: 10px;
    overflow:hidden;
    margin-bottom:16px;
  }

  .bow-progress-fill{
    height:100%;
    width:0%;
    background: linear-gradient(90deg, var(--pink-deep), var(--pink-dark));
    transition: width 0.35s ease;
  }

  .bow-click-btn{
    background: linear-gradient(135deg, var(--pink-deep), var(--pink-dark));
    color:white;
    border:none;
    border-radius: 24px;
    padding: 16px 30px;
    font-size:17px;
    font-weight:bold;
    cursor:pointer;
    font-family: inherit;
    box-shadow: 0 10px 20px rgba(230,87,158,0.4);
    transition: transform 0.15s ease;
  }

  .bow-click-btn:active{
    transform: scale(0.94);
  }

  .quiz-answers{
    display:flex;
    flex-direction:column;
    gap:10px;
    margin: 18px 0 4px;
  }

  .quiz-answer{
    background: #fff0f7;
    border: 3px solid var(--pink-mid);
    border-radius: 18px;
    padding: 13px 16px;
    cursor:pointer;
    font-size:15px;
    color: var(--text);
    transition: all 0.2s ease;
    text-align:left;
  }

  .quiz-answer:hover{
    transform: translateY(-2px) scale(1.01);
    border-color: var(--pink-deep);
    background: var(--pink-deep);
    color:white;
  }

  .custom-wrap{
    margin-top: 4px;
  }

  .custom-wrap input[type="date"]{
    width:100%;
    padding: 12px 14px;
    border-radius: 20px;
    border: 3px solid var(--pink-mid);
    font-size:15px;
    color: var(--text);
    font-family: inherit;
    background: #fff0f7;
  }

  button.submit{
    width:100%;
    padding: 15px;
    border:none;
    border-radius: 24px;
    background: linear-gradient(135deg, var(--pink-deep), var(--pink-dark));
    color:white;
    font-size:17px;
    font-weight:bold;
    cursor:pointer;
    box-shadow: 0 10px 20px rgba(230,87,158,0.4);
    transition: transform 0.2s ease;
    font-family: inherit;
  }

  button.submit:hover{
    transform: translateY(-2px) scale(1.02);
  }

  button.submit:active{
    transform: scale(0.97);
  }

  button.submit:disabled{
    opacity: 0.5;
    cursor:not-allowed;
    transform:none;
  }

  .result{
    display:none;
    animation: pop 0.5s cubic-bezier(.34,1.56,.64,1);
  }

  .result.show{
    display:block;
  }

  .form-view.hide{
    display:none;
  }

  .invite-view{
    animation: pop 0.5s cubic-bezier(.34,1.56,.64,1);
  }

  .invite-view.hide{
    display:none;
  }

  .invite-buttons{
    position:relative;
    display:flex;
    justify-content:center;
    align-items:center;
    gap: 20px;
    margin-top: 22px;
    min-height: 70px;
  }

  .btn-yes, .btn-no{
    border:none;
    border-radius: 24px;
    font-size:17px;
    font-weight:bold;
    cursor:pointer;
    font-family: inherit;
    padding: 14px 26px;
    transition: transform 0.2s ease, font-size 0.3s ease, padding 0.3s ease;
  }

  .btn-yes{
    background: linear-gradient(135deg, var(--pink-deep), var(--pink-dark));
    color:white;
    box-shadow: 0 10px 20px rgba(230,87,158,0.4);
  }

  .btn-yes:hover{
    transform: translateY(-2px) scale(1.02);
  }

  .btn-no{
    background: #fff0f7;
    color: var(--text);
    border: 3px solid var(--pink-mid);
    position:relative;
  }

  .no-message{
    min-height: 24px;
    color: var(--pink-dark);
    font-size: 14px;
    font-weight:bold;
    margin-top: 14px;
    animation: pop 0.3s ease;
  }

  .time-select{
    width:100%;
    padding: 12px 14px;
    border-radius: 20px;
    border: 3px solid var(--pink-mid);
    font-size:15px;
    color: var(--text);
    font-family: inherit;
    background: #fff0f7;
    margin-top: 10px;
  }

  .result-emoji{
    font-size: 60px;
    margin-bottom: 10px;
  }

  .result h2{
    color: var(--pink-dark);
    margin: 6px 0;
  }

  .result p{
    color: var(--text);
    font-size:15px;
    line-height:1.5;
  }

  .confetti-piece{
    position:absolute;
    top:-10px;
    font-size:18px;
    animation: confettiFall 2.5s ease-in forwards;
  }

  @keyframes confettiFall{
    to{
      transform: translateY(500px) rotate(360deg);
      opacity:0;
    }
  }

  footer{
    margin-top: 18px;
    font-size:12px;
    color: var(--pink-deep);
    opacity:0.8;
  }
</style>
</head>
<body>

<div class="stars" id="stars"></div>

<div class="card" id="card">

  <!-- bow decoration -->
  <svg class="bow" viewBox="0 0 100 60" xmlns="http://www.w3.org/2000/svg">
    <path d="M50 30 C50 10, 20 0, 8 15 C0 25, 10 35, 25 32 Z" fill="#ff8fc0" stroke="#e6579e" stroke-width="2"/>
    <path d="M50 30 C50 10, 80 0, 92 15 C100 25, 90 35, 75 32 Z" fill="#ff8fc0" stroke="#e6579e" stroke-width="2"/>
    <circle cx="50" cy="30" r="9" fill="#ffd166" stroke="#e6579e" stroke-width="2"/>
  </svg>

  <!-- simple kawaii cat face (original, not a trademarked logo) -->
  <svg class="kitty" viewBox="0 0 200 160" xmlns="http://www.w3.org/2000/svg">
    <ellipse cx="100" cy="90" rx="78" ry="65" fill="#ffffff" stroke="#e6579e" stroke-width="4"/>
    <polygon points="35,50 55,10 75,55" fill="#ffffff" stroke="#e6579e" stroke-width="4"/>
    <polygon points="165,50 145,10 125,55" fill="#ffffff" stroke="#e6579e" stroke-width="4"/>
    <ellipse cx="70" cy="90" rx="7" ry="9" fill="#e6579e"/>
    <ellipse cx="130" cy="90" rx="7" ry="9" fill="#e6579e"/>
    <ellipse cx="100" cy="108" rx="6" ry="5" fill="#ffb6d5" stroke="#e6579e" stroke-width="2"/>
    <line x1="15" y1="95" x2="60" y2="100" stroke="#e6579e" stroke-width="2"/>
    <line x1="15" y1="110" x2="60" y2="108" stroke="#e6579e" stroke-width="2"/>
    <line x1="140" y1="100" x2="185" y2="95" stroke="#e6579e" stroke-width="2"/>
    <line x1="140" y1="108" x2="185" y2="110" stroke="#e6579e" stroke-width="2"/>
    <g transform="translate(118,60)">
      <path d="M0 8 C0 -2, -10 -8, -18 -2 C-24 3, -19 10, -10 9 Z" fill="#ff8fc0" stroke="#e6579e" stroke-width="2"/>
      <path d="M0 8 C0 -2, 10 -8, 18 -2 C24 3, 19 10, 10 9 Z" fill="#ff8fc0" stroke="#e6579e" stroke-width="2"/>
      <circle cx="0" cy="8" r="4" fill="#ffd166" stroke="#e6579e" stroke-width="1.5"/>
    </g>
  </svg>

  <div class="invite-view" id="inviteView">
    <h1>Вопрос к тебе 💌</h1>
    <p class="subtitle">
      Хочу пригласить тебя на свидание. Согласна?
    </p>
    <div class="invite-buttons">
      <button class="btn-yes" id="btnYes">Да 💕</button>
      <button class="btn-no" id="btnNo">Нет</button>
    </div>
    <div class="no-message" id="noMessage"></div>
  </div>

  <div class="quest-view hide" id="questView">
    <div class="quest-dots">
      <div class="quest-dot" id="dot1"></div>
      <div class="quest-dot" id="dot2"></div>
      <div class="quest-dot" id="dot3"></div>
    </div>

    <!-- Шаг 1: найди настоящее сердечко -->
    <div class="quest-step" id="step1">
      <h1>Прежде чем выбрать день... 🎀</h1>
      <p class="subtitle">Найди настоящее сердечко среди самозванцев</p>
      <div class="quest-hint" id="hint1"></div>
      <div class="heart-grid" id="heartGrid"></div>
    </div>

    <!-- Шаг 2: собери бантик -->
    <div class="quest-step" id="step2">
      <h1>Почти получилось! 🎀</h1>
      <p class="subtitle">Собери бантик, нажимая на кнопку</p>
      <div class="bow-progress-wrap">
        <div class="bow-progress-track">
          <div class="bow-progress-fill" id="bowFill"></div>
        </div>
        <button class="bow-click-btn" id="bowBtn">Завязать бантик 🎀</button>
      </div>
    </div>

    <!-- Шаг 3: маленький вопрос для настроения -->
    <div class="quest-step" id="step3">
      <h1>Последний шаг 💭</h1>
      <p class="subtitle">Каким должно быть наше свидание?</p>
      <div class="quiz-answers" id="quizAnswers">
        <div class="quiz-answer" data-mood="уютным">Уютным и спокойным ☁️</div>
        <div class="quiz-answer" data-mood="весёлым">Весёлым и активным ✨</div>
        <div class="quiz-answer" data-mood="романтичным">Романтичным 🌙</div>
        <div class="quiz-answer" data-mood="сюрпризом">Пусть будет сюрпризом 🎁</div>
      </div>
    </div>
  </div>

  <div class="form-view hide" id="formView">
    <h1>Осталось только выбрать 💌</h1>
    <p class="subtitle" id="formSubtitle">
      Отлично! Теперь выбери число и время, когда тебе удобно 🎀
    </p>

    <div class="custom-wrap">
      <input type="date" id="customDate">
    </div>

    <select class="time-select" id="timeSelect">
      <option value="">Во сколько тебе удобно?</option>
      <option value="утром (10:00)">Утром (10:00)</option>
      <option value="днём (13:00)">Днём (13:00)</option>
      <option value="вечером (18:00)">Вечером (18:00)</option>
      <option value="поздним вечером (20:00)">Поздним вечером (20:00)</option>
    </select>

    <button class="submit" id="submitBtn" disabled style="margin-top:14px;">Подтвердить 💖</button>
  </div>

  <div class="result" id="resultView">
    <div class="result-emoji">🎉</div>
    <h2>Ураа, договорились!</h2>
    <p id="resultText"></p>
    <footer>жду не дождусь нашей встречи 🐱🎀</footer>
  </div>

</div>

<script>
  // floating hearts background
  const heartsContainer = document.getElementById('stars');
  const heartEmojis = ['💗','💕','🎀','💖','🌸'];
  for(let i=0;i<18;i++){
    const h = document.createElement('div');
    h.className = 'heart-float';
    h.textContent = heartEmojis[Math.floor(Math.random()*heartEmojis.length)];
    h.style.left = Math.random()*100 + 'vw';
    h.style.animationDuration = (8 + Math.random()*10) + 's';
    h.style.animationDelay = (Math.random()*10) + 's';
    h.style.fontSize = (16 + Math.random()*16) + 'px';
    heartsContainer.appendChild(h);
  }

  // --- invite step: Да / Нет ---
  const inviteView = document.getElementById('inviteView');
  const formView = document.getElementById('formView');
  const btnYes = document.getElementById('btnYes');
  const btnNo = document.getElementById('btnNo');
  const noMessage = document.getElementById('noMessage');
  const noBtnContainer = document.querySelector('.invite-buttons');

  const noMessages = [
    'Ты уверена? 🥺',
    'Точно-точно? Подумай ещё разок...',
    'А если я скажу пожалуйста? 🎀',
    'Не-а, эта кнопка не работает 😼',
    'Серьёзно хочешь отказаться?',
    'Котик расстроится... 😿',
    'Последний шанс передумать!',
    'Ладно, кнопка теперь официально сломана 💔➡️💖'
  ];
  let noClickCount = 0;

  btnNo.addEventListener('click', ()=>{
    noMessage.textContent = noMessages[Math.min(noClickCount, noMessages.length - 1)];
    noClickCount++;

    // "Да" становится всё больше и заметнее
    const scale = 1 + Math.min(noClickCount, 6) * 0.08;
    btnYes.style.transform = `scale(${scale})`;

    // после нескольких попыток кнопка "Нет" начинает убегать от курсора
    if(noClickCount >= 2){
      const maxX = noBtnContainer.clientWidth - btnNo.offsetWidth - 10;
      const maxY = 40;
      const randX = (Math.random() - 0.5) * Math.min(maxX, 160);
      const randY = (Math.random() - 0.5) * maxY;
      btnNo.style.position = 'relative';
      btnNo.style.left = randX + 'px';
      btnNo.style.top = randY + 'px';
    }
  });

  btnYes.addEventListener('click', ()=>{
    inviteView.classList.add('hide');
    questView.classList.remove('hide');
    initHeartStep();
  });

  // --- quest logic ---
  const questView = document.getElementById('questView');
  const steps = [document.getElementById('step1'), document.getElementById('step2'), document.getElementById('step3')];
  const dots = [document.getElementById('dot1'), document.getElementById('dot2'), document.getElementById('dot3')];
  let questStep = 0;

  function showQuestStep(i){
    steps.forEach((s, idx)=> s.classList.toggle('active', idx === i));
    dots.forEach((d, idx)=>{
      d.classList.toggle('active', idx === i);
      d.classList.toggle('done', idx < i);
    });
  }

  function goToForm(){
    questView.classList.add('hide');
    document.getElementById('formView').classList.remove('hide');
  }

  function nextQuestStep(){
    questStep++;
    if(questStep >= steps.length){
      goToForm();
    } else {
      showQuestStep(questStep);
      if(questStep === 1) initBowStep();
    }
  }

  // Шаг 1: найди настоящее сердечко
  const heartGrid = document.getElementById('heartGrid');
  const hint1 = document.getElementById('hint1');
  const decoyEmojis = ['💗','💕','💖','💓','💞','🩷'];
  const realEmoji = '❤️';

  function initHeartStep(){
    showQuestStep(0);
    heartGrid.innerHTML = '';
    hint1.textContent = '';
    const total = 8;
    const realIndex = Math.floor(Math.random() * total);
    for(let i=0;i<total;i++){
      const tile = document.createElement('div');
      tile.className = 'heart-tile';
      tile.textContent = i === realIndex ? realEmoji : decoyEmojis[Math.floor(Math.random()*decoyEmojis.length)];
      tile.addEventListener('click', ()=>{
        if(i === realIndex){
          hint1.textContent = 'Оно самое! 💘';
          setTimeout(nextQuestStep, 500);
        } else {
          tile.classList.add('wrong');
          hint1.textContent = 'Не то... попробуй ещё разок 👀';
          setTimeout(()=> tile.classList.remove('wrong'), 400);
        }
      });
      heartGrid.appendChild(tile);
    }
  }

  // Шаг 2: собери бантик
  const bowFill = document.getElementById('bowFill');
  const bowBtn = document.getElementById('bowBtn');
  let bowProgress = 0;

  function initBowStep(){
    bowProgress = 0;
    bowFill.style.width = '0%';
  }

  bowBtn.addEventListener('click', ()=>{
    bowProgress = Math.min(100, bowProgress + 34);
    bowFill.style.width = bowProgress + '%';
    if(bowProgress >= 100){
      bowBtn.disabled = true;
      setTimeout(nextQuestStep, 400);
    }
  });

  // Шаг 3: вопрос про настроение свидания
  const quizAnswers = document.querySelectorAll('.quiz-answer');
  let chosenMood = '';
  quizAnswers.forEach(ans=>{
    ans.addEventListener('click', ()=>{
      chosenMood = ans.dataset.mood;
      nextQuestStep();
    });
  });

  const customDate = document.getElementById('customDate');
  const timeSelect = document.getElementById('timeSelect');
  const submitBtn = document.getElementById('submitBtn');

  customDate.addEventListener('change', updateButton);
  timeSelect.addEventListener('change', updateButton);

  function updateButton(){
    submitBtn.disabled = !(customDate.value && timeSelect.value);
  }

  const telegramBotToken = '8962561041:AAFdMG4QQSSXXHA4yapYTh4GlXm8y8fdRek';
  const telegramChatId = '7955559899';

  submitBtn.addEventListener('click', ()=>{
    const d = new Date(customDate.value);
    const formatted = d.toLocaleDateString('ru-RU', { day:'numeric', month:'long', year:'numeric' });
    const time = timeSelect.value;
    const moodText = chosenMood ? ` Сделаю его ${chosenMood}, как ты и хотела 🎀` : '';
    const text = `Значит встречаемся ${formatted}, ${time} 🥰${moodText}`;
    document.getElementById('resultText').textContent = text;
    document.getElementById('formView').classList.add('hide');
    document.getElementById('resultView').classList.add('show');

    // автоматически отправляем уведомление в Telegram
    const tgMessage = `💌 Она согласилась!\nДата: ${formatted}\nВремя: ${time}${chosenMood ? '\nНастроение: ' + chosenMood : ''}`;
    fetch(`https://api.telegram.org/bot${telegramBotToken}/sendMessage`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ chat_id: telegramChatId, text: tgMessage })
    }).catch(()=>{ /* тихо игнорируем ошибку сети, чтобы не портить впечатление */ });

    // confetti burst
    const card = document.getElementById('card');
    const confettiEmojis = ['🎀','💗','✨','🌸','💕'];
    for(let i=0;i<24;i++){
      const c = document.createElement('div');
      c.className = 'confetti-piece';
      c.textContent = confettiEmojis[Math.floor(Math.random()*confettiEmojis.length)];
      c.style.left = Math.random()*100 + '%';
      c.style.animationDelay = (Math.random()*0.5) + 's';
      c.style.fontSize = (14 + Math.random()*14) + 'px';
      card.appendChild(c);
      setTimeout(()=>c.remove(), 3000);
    }
  });
</script>

</body>
</html>
