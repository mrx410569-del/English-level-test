<!doctype html>
<html lang="uz">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Ingliz tili daraja testi</title>
<meta name="claude:search" content="An English level placement test with an Uzbek interface. The visitor enters their name and birth year, can add a photo, answers 10 grammar and then 10 vocabulary questions, climbs a level ladder, and sees an estimated CEFR level from A1 to C1.">
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@700;800&family=Figtree:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{color-scheme:light;--bg:#e9edff;--card:#fff;--ink:#121640;--mut:#555b86;--line:#d3d8f5;--acc:#4b35f5;--on:#fff;--hi:#ffd23f;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){color-scheme:dark;--bg:#0c0e27;--card:#171a40;--ink:#f0f1ff;--mut:#a9aed8;--line:#30356a;--acc:#9b8cff;--on:#0c0e27}}
:root[data-theme=dark]{color-scheme:dark;--bg:#0c0e27;--card:#171a40;--ink:#f0f1ff;--mut:#a9aed8;--line:#30356a;--acc:#9b8cff;--on:#0c0e27}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:17px/1.5 Figtree,system-ui,sans-serif;padding:20px 16px 110px}
.wrap{max-width:580px;margin:auto}
.ladder{display:grid;grid-template-columns:repeat(5,1fr);gap:6px;align-items:end;margin-bottom:16px}
.ladder span{background:var(--card);color:var(--mut);border-radius:10px 10px 4px 4px;text-align:center;font:800 1rem "Bricolage Grotesque",system-ui,sans-serif;padding-top:6px;transition:background .3s}
.ladder span:nth-child(1){height:36px}.ladder span:nth-child(2){height:48px}.ladder span:nth-child(3){height:60px}.ladder span:nth-child(4){height:72px}.ladder span:nth-child(5){height:84px}
.ladder span.on{background:var(--hi);color:#121640}
main{background:var(--card);border-radius:24px;padding:28px 22px;box-shadow:0 8px 0 var(--line)}
h1{font:800 clamp(1.7rem,7vw,2.4rem)/1.12 "Bricolage Grotesque",system-ui,sans-serif;margin:6px 0 12px;overflow-wrap:anywhere}
p{color:var(--mut);margin:6px 0}
label{display:block;margin-top:14px;font-weight:600}
input{width:100%;padding:14px;margin-top:4px;font:inherit;color:var(--ink);background:var(--card);border:2px solid var(--line);border-radius:12px}
button{font:inherit;font-weight:600;cursor:pointer;width:100%;padding:15px 16px;margin-top:12px;border-radius:14px;border:2px solid var(--line);background:var(--card);color:var(--ink);text-align:left}
button:hover{border-color:var(--acc)}
button.go{background:var(--acc);color:var(--on);border-color:var(--acc);text-align:center;margin-top:24px}
:focus-visible{outline:3px solid var(--acc);outline-offset:2px}
.part{display:flex;justify-content:space-between;color:var(--mut);font-weight:600}
progress{width:100%;height:8px;accent-color:var(--acc)}
.big{font:800 6rem/1 "Bricolage Grotesque",system-ui,sans-serif;color:var(--acc);margin:8px 0}
.top{display:flex;gap:14px;justify-content:space-between;border-block:2px solid var(--ink);padding:12px 0}
dl{margin:0;min-width:0;overflow-wrap:anywhere}dt{color:var(--mut);font-size:.8rem}dd{margin:0 0 8px;font-weight:600}
.foto{width:105px;height:135px;object-fit:cover;border:2px solid var(--line);flex:none}
.scores{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:8px;margin:16px 0;text-align:center}
.scores div{border:2px solid var(--ink);padding:10px 2px}.scores span{display:block;font-size:.8rem}.scores strong{font:800 1.7rem "Bricolage Grotesque",system-ui,sans-serif}
.help{position:fixed;right:12px;bottom:0;margin-bottom:calc(12px + env(safe-area-inset-bottom,0px));background:var(--ink);color:var(--bg);text-decoration:none;border-radius:16px;padding:10px 14px;font-size:.85rem;line-height:1.35;max-width:260px}
.help b{display:block}
</style>
</head>
<body>
<div class="wrap">
<div class="ladder" aria-hidden="true"><span>A1</span><span>A2</span><span>B1</span><span>B2</span><span>C1</span></div>
<main id="app"></main>
</div>
<a class="help" href="https://t.me/bunyodbe1o" target="_blank" rel="noopener">Ilovaga nima yetishmayapti?<b>Telegram: @bunyodbe1o</b></a>
<script>
// 20 o‘rin, har birida shu darajadagi 8 ta savol; birinchi variant to‘g‘ri
const B=[["My parents ___ at home now.|are|is|am|be", "He ___ football on Sundays.|plays|play|playing|is play", "I ___ got a new phone.|have|has|am|is", "___ your sister work here?|Does|Do|Is|Are", "We ___ like cold weather.|don’t|doesn’t|aren’t|isn’t", "This is Anna. ___ car is red.|Her|His|She|Hers", "There ___ a bank near my house.|is|are|have|be", "I can ___ very fast.|swim|to swim|swimming|swims"], ["She is ___ engineer.|an|a|some|two", "___ are my keys over there.|Those|This|That|It", "The cat is sleeping ___ the bed. It’s hidden below it.|under|on|between|into", "They ___ TV at the moment.|are watching|watches|watching|watch", "___ do you live? In Bukhara.|Where|When|Who|Why", "I have two ___.|children|childs|childrens|child", "Please give the book to ___.|me|I|my|mine", "We usually get up ___ seven o’clock.|at|in|on|to"], ["I ___ my homework last night.|did|do|have did|doing", "She ___ to school yesterday because she was ill.|didn’t go|didn’t went|doesn’t go|not went", "February is ___ month of the year.|the shortest|shorter|the most short|shortest than", "We are going ___ our grandparents tomorrow.|to visit|visit|visiting|visited", "I was cooking when he ___.|arrived|was arrive|arrives|has arrive", "There isn’t ___ milk in the fridge.|any|some|many|a", "You ___ smoke here. It’s forbidden.|mustn’t|don’t have to|needn’t|couldn’t to", "Tashkent is ___ than my town.|bigger|more big|biggest|the bigger"], ["Have you ever ___ to Samarkand?|been|being|be|went", "I’m interested ___ history.|in|on|at|for", "He drives very ___.|carefully|careful|care|more careful", "I think it ___ rain tomorrow.|will|is|does|has", "She enjoys ___ in the park.|walking|to walk|walk|walked", "How ___ apples do you need?|many|much|long|far", "We ___ live in a village, but now we live in a city.|used to|use to|are used|would to", "If you heat ice, it ___.|melts|melt|would melt|melted"], ["By the time we got there, the film ___.|had started|has started|starts|was start", "I ___ English for five years, and I still study it.|have been learning|am learning|learn|was learning", "If I had more time, I ___ a second language.|would learn|will learn|learned|had learned", "English ___ in many countries.|is spoken|speaks|is speaking|has spoken", "He asked me where I ___.|lived|do I live|did I live|am living I", "That’s the man ___ car was stolen.|whose|who|which|whom", "You’d better ___ a doctor.|see|to see|seeing|saw", "I’m looking forward ___ you.|to seeing|to see|seeing|for seeing"], ["She has lived here ___ 2018.|since|for|from|during", "I wasn’t ___ to lift the box.|strong enough|enough strong|too strong|so strong", "You ___ be tired after such a long flight.|must|can|would to|ought", "I’ll call you as soon as I ___.|arrive|will arrive|would arrive|am arrive", "The phone rang while I ___ a shower.|was having|have|had had|am having", "She suggested ___ a taxi.|taking|to take|take|us to take", "Neither of the answers ___ correct.|is|be|being|have", "I’m not sure ___ he will agree.|whether|that if|what|which"], ["If she had studied harder, she ___ the exam.|would have passed|would pass|will have passed|had passed", "The report must ___ by Friday.|be submitted|submit|be submitting|have submit", "He denied ___ the window.|breaking|to break|break|that break", "I’d rather you ___ here.|didn’t smoke|don’t smoke|not smoke|won’t smoke", "By next June, I ___ from university.|will have graduated|will graduating|have graduated|am graduate", "She made me ___ for an hour.|wait|to wait|waiting|waited", "The more you practise, ___ you become.|the better|better|the best|more good", "I regret ___ you that your application was unsuccessful.|to inform|informing|inform|to have informing"], ["___ being tired, she carried on working.|In spite of|Although|Even though|However", "He talks as if he ___ everything.|knew|will know|has know|knowing", "You needn’t ___ so much food; only two guests came.|have cooked|cook|cooked|to cook", "The city ___ I grew up has changed a lot.|where|which|that|whose", "It’s high time we ___ home.|went|go|will go|have gone", "I had my car ___ yesterday.|repaired|repair|to repair|repairing", "Hardly anyone came, ___?|did they|didn’t they|did he not|came they", "Supposing you ___ the lottery, what would you do?|won|will win|have win|would win"], ["Not only ___ late, but he also forgot the documents.|was he|he was|he had been|did he be", "Had I known about the delay, I ___ earlier.|wouldn’t have left|won’t leave|don’t leave|hadn’t left", "It is essential that every student ___ on time.|be|will be|would be|being", "Only after the meeting ___ the truth.|did I learn|I learned|I did learn|learned I", "___ the weather improve, we will go ahead.|Should|Would|If|Unless", "So severe ___ that schools were closed.|was the storm|the storm was|did the storm|the storm had", "He is said ___ the country last year.|to have left|to leave|that he left|having been leave", "___ what to do, she asked for advice.|Not knowing|Not known|Knowing not to|Didn’t know"], ["Under no circumstances ___ this door be opened.|should|it should|not|does", "But for your help, we ___.|would have failed|will fail|had failed|would fail to have", "Little ___ that he was being watched.|did he realise|he realised|he did realise|realised he", "The proposal, ___ merits are obvious, was rejected.|whose|which|its|that", "Were the government ___ taxes, spending would fall.|to raise|raising|raise|raised", "No sooner had we sat down ___ the lights went out.|than|when|that|then", "Difficult ___ it may seem, the task can be done.|though|although|despite|even", "She would sooner resign ___ accept the new terms.|than|that|to|then"], ["You sleep in a ___.|bedroom|kitchen|bathroom|garage", "The sky is usually ___ on a sunny day.|blue|green|brown|pink", "My mother’s brother is my ___.|uncle|aunt|cousin|nephew", "We buy bread at a ___.|bakery|library|museum|station", "You wear ___ on your feet.|shoes|gloves|hats|scarves", "The day after Monday is ___.|Tuesday|Thursday|Sunday|Friday", "The opposite of “big” is ___.|small|long|high|fat", "You write with a ___.|pen|fork|cup|key"], ["A ___ helps sick people.|doctor|pilot|farmer|singer", "I ___ my teeth every morning.|brush|cook|read|drive", "A banana is a kind of ___.|fruit|vegetable|meat|drink", "It’s very cold. Put on your ___.|coat|shorts|sandals|swimsuit", "You can see many books in a ___.|library|bakery|bank|garage", "The opposite of “open” is ___.|closed|clean|new|full", "There are sixty ___ in an hour.|minutes|seconds|days|weeks", "A fish lives in ___.|water|sand|a tree|the sky"], ["I need to ___ a photo of this.|take|do|make up|get off", "The bus was ___, so I had to stand.|crowded|empty|quiet|cheap", "Can you ___ off the light?|turn|open|close|put up", "He ___ a lot of money on clothes.|spends|passes|uses up to|pays", "The film was so ___ that I fell asleep.|boring|exciting|funny|thrilling", "A return ___ to London costs £30.|ticket|receipt|bill|note", "Could you ___ me the way to the station?|tell|say|speak|talk", "I ___ a mistake in the test.|made|did|took|had done"], ["My flight was ___ because of fog.|delayed|improved|invited|borrowed", "You should ___ your homework before dinner.|do|make|take|give", "She is very ___: she always gives presents.|generous|selfish|shy|lazy", "Let’s ___ at the station at five.|meet|know|find out|visit to", "I can’t ___ a new car; it’s too expensive.|afford|offer|spend|earn", "The shop is ___ the bank and the café.|between|among of|along|through", "Please ___ in this form.|fill|write up to|put on|set", "He ___ the exam and got a certificate.|passed|failed|missed|lost"], ["We had to ___ the match because of rain.|postpone|prevent|propose|pretend", "She gave me some useful ___.|advice|advise|advices|an advise", "I get ___ well with my neighbours.|on|in|up|off to", "The company will ___ fifty new workers.|employ|apply|resign|retire", "Air ___ is a serious problem in big cities.|pollution|population|solution|pollen", "He apologised ___ being late.|for|of|about to|with", "It is ___ to park here without a permit.|illegal|unable|impolitely|uneasy", "I’ve run ___ of sugar.|out|off|away|down to"], ["This job requires a lot of ___.|patience|patient|patiently|patients", "She has a good ___ with her colleagues.|relationship|relative|relation to|relativity", "Prices have ___ sharply this year.|risen|raised|arisen|roused", "I can’t ___ this noise any longer.|stand|support|suffer from|hold on", "The museum is well ___ a visit.|worth|value|cost|deserve", "He gave up smoking to ___ his health.|improve|increase|grow|rise", "Make sure you ___ a reservation.|make|do|take up|give", "They finally ___ an agreement.|reached|arrived|succeeded|got to at"], ["The research ___ light on the causes of the disease.|sheds|puts|gives off|takes", "Many species are on the ___ of extinction.|verge|edge up|border|margin", "We need to ___ into account the cost of transport.|take|make|put|hold", "The evidence is not ___ enough to prove his guilt.|conclusive|exclusive|inclusive|elusive", "Tourism makes a major ___ to the economy.|contribution|distribution|attribution|constitution", "The factory had to ___ off a hundred workers.|lay|put|take|set", "Her argument doesn’t hold ___.|water|air|ground to|weight up", "Demand for electric cars has increased ___.|considerably|considerate|considering|considerable"], ["The two theories are ___ contradictory.|mutually|commonly|jointly|equally to", "The government plans to ___ down on tax evasion.|crack|break|cut out|knock", "He is fully ___ of the risks.|aware|alert to of|familiar|acquainted", "The new policy had an adverse ___ on small firms.|effect|affect|effort|infection", "She ___ the offer because the salary was too low.|turned down|put off|gave up|looked down", "Access to clean water is a basic human ___.|right|law|permit|duty", "The figures ___ for 40% of total sales.|account|count|consist|amount", "The project is economically ___.|viable|visible|variable|valiant"], ["The speaker’s remarks were deliberately ___, open to two readings.|ambiguous|ambitious|amicable|ample", "Smartphones have become ___ in modern life.|ubiquitous|unanimous|obsolete|scarce", "The drug can ___ the symptoms but not cure the disease.|alleviate|aggravate|allocate|alienate", "His account does not ___ with the witnesses’ statements.|tally|rally|tackle|dwell", "The committee reached a ___ decision; no one disagreed.|unanimous|anonymous|arbitrary|tentative", "Scientists remain ___ about the claim until it is replicated.|sceptical|gullible|credible|septic", "The reforms were met with ___ opposition.|fierce|heavy-duty|thick|steep", "Economic growth may ___ social inequality, making it worse.|exacerbate|exonerate|emulate|eradicate"], ["The findings ___ the need for further study.|underscore|undermine|undergo|undertake", "Her explanation was ___: short but very clear.|succinct|verbose|obscure|tedious", "The company’s profits have been ___, rising and falling unpredictably.|volatile|static|steadfast|uniform", "The old law is now ___ and no longer used.|obsolete|obstinate|absolute|obscene", "He has a ___ for exaggeration.|penchant|pendant|pension|pittance", "The evidence ___ his theory, showing it to be false.|refutes|refuses|reinforces|refines", "We must not ___ the importance of sleep.|underestimate|overlook at|understate about|undercut", "The two issues are ___ linked and cannot be separated.|inextricably|inexplicably|inadvertently|indifferently"]];
const mix=a=>a.map(t=>[Math.random(),t]).sort((x,y)=>x[0]-y[0]).map(x=>x[1]);
let mem={};
// Har o‘rin uchun navbat: 8 tasi tugamaguncha savol qaytarilmaydi
function pick(){
 try{mem=JSON.parse(localStorage.getItem('navbat'))||mem}catch(e){}
 const set=B.map((slot,k)=>{
  let m=mem[k]||{q:[]};
  if(!m.q.length){m.q=mix([0,1,2,3,4,5,6,7]);if(m.q[7]===m.last)m.q.reverse()}
  m.last=m.q.pop();mem[k]=m;return slot[m.last].split('|')});
 try{localStorage.setItem('navbat',JSON.stringify(mem))}catch(e){}
 return set;
}
let Q;
const app=document.getElementById('app'),L=document.querySelectorAll('.ladder span');
let user,i,ans,photo='';
const light=n=>L.forEach((s,k)=>s.classList.toggle('on',k<n));
function el(tag,text,cls){const e=document.createElement(tag);if(text)e.textContent=text;if(cls)e.className=cls;return e}
function start(){
 light(0);
 app.innerHTML=`<h1>Ingliz tilida qaysi pog‘onadasiz?</h1><p>Avval 10 ta grammar, keyin 10 ta vocabulary savoli.</p>
 <form><label>Ism<input name="ism" required pattern=".*\\S.*"></label>
 <label>Familiya<input name="fam" required pattern=".*\\S.*"></label>
 <label>Tug‘ilgan yil<input type="number" name="yil" min="1926" max="2022" required></label>
 <label>Rasm (ixtiyoriy)<input type="file" id="rasm" accept="image/*"></label>
 <button class="go">Testni boshlash</button></form>`;
 photo='';app.querySelector('#rasm').onchange=e=>{const f=e.target.files[0];photo='';if(!f)return;const r=new FileReader();r.onload=()=>photo=r.result;r.readAsDataURL(f)};
 app.querySelector('form').onsubmit=e=>{e.preventDefault();user=Object.fromEntries(new FormData(e.target));i=0;ans=[];Q=pick();ask()};
}
function ask(){
 const [q,...o]=Q[i],k=i%10;
 light(Math.floor(k/2)+1);
 app.innerHTML='';
 const head=el('div','','part');head.append(el('span',i<10?'Grammar':'Vocabulary'),el('span',`${k+1} / 10`));
 const p=el('progress');p.max=20;p.value=i;
 app.append(head,p,el('h1',q));
 o.map(t=>[Math.random(),t]).sort((a,b)=>a[0]-b[0]).forEach(([,t])=>{
  const b=el('button',t);b.onclick=e=>{if(e.detail>1)return;ans.push(t===o[0]);++i<20?ask():result()};app.append(b)});
 scrollTo(0,0);
}
function result(){
 const sum=a=>a.filter(Boolean).length,n=sum(ans);
 const x=n<=4?0:n<=8?1:n<=12?2:n<=16?3:4;
 const lv=[['A1','Boshlang‘ich'],['A2','Elementar'],['B1','O‘rta'],['B2','O‘rtadan yuqori'],['C1','Ilg‘or']][x];
 light(x+1);app.innerHTML='';
 const b=el('button','Qaytadan boshlash','go');b.onclick=start;
 const top=el('div','','top'),info=el('dl');
 const row=(d,k,v)=>d.append(el('dt',k),el('dd',v));
 row(info,'Familiya',user.fam.trim());row(info,'Ism',user.ism.trim());row(info,'Tug‘ilgan yil',user.yil);row(info,'Test sanasi',new Date().toLocaleDateString('ru-RU'));
 top.append(info);
 if(photo){const im=el('img','','foto');im.src=photo;im.alt='Nomzod rasmi';top.append(im)}
 const sc=el('div','','scores');
 [['Grammar',`${sum(ans.slice(0,10))}/10`],['Vocabulary',`${sum(ans.slice(10))}/10`],['CEFR',lv[0]]].forEach(([k,v])=>{const c=el('div');c.append(el('span',k),el('strong',v));sc.append(c)});
 app.append(el('h1','Test natijasi'),top,sc,el('p',`Daraja: ${lv[1]}`),b);
 scrollTo(0,0);
}
start();
</script>
</body>
</html>
