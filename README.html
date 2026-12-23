<!DOCTYPE html>
<html lang="en"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>YYAS 2027 Eligibility & Fit Assessment</title>
<link href="https://fonts.googleapis.com/css2?family=EB+Garamond:wght@500&family=Source+Sans+3:wght@400;600;700&display=swap" rel="stylesheet">
<style>
:root{--blue:#00356b;--link:#286dc0;--grey:#f2f2f2;--line:#ddd;--ink:#222}
*{box-sizing:border-box;margin:0;padding:0}
body{background:#fff;color:var(--ink);font:400 1.05rem/1.6 'Source Sans 3',Arial,sans-serif}
h1,h2,.question-text{font-family:'EB Garamond',Georgia,serif;font-weight:500;line-height:1.25;color:var(--blue)}
.bar-top{background:var(--blue);color:#fff;padding:10px max(20px,calc(50% - 380px));font:1.3rem 'EB Garamond',Georgia,serif}
.container{max-width:800px;margin:auto;padding:0 20px 32px}
header{padding:32px 0 16px;border-bottom:1px solid var(--line)}
h1{font-size:clamp(2.1rem,6vw,3rem);margin-bottom:8px}
.dates{list-style:none;background:var(--grey);border-top:4px solid var(--blue);padding:16px 20px;margin:24px 0}
.dates strong{color:var(--blue)}
.intro{margin-bottom:28px}
h2{font-size:1.9rem}
.progress-bar{height:4px;background:var(--line);position:sticky;top:0;margin-bottom:28px}
.progress{height:100%;width:0;background:var(--blue)}
.question{padding-bottom:24px;margin-bottom:24px;border-bottom:1px solid var(--line)}
.question-text{display:flex;gap:10px;font-size:1.35rem;margin-bottom:12px}
.options{display:grid;gap:8px}
.option{display:flex;gap:12px;padding:11px 14px;border:1px solid #bbb;cursor:pointer}
.option:hover{border-color:var(--blue);background:var(--grey)}
.option.selected{background:var(--blue);border-color:var(--blue);color:#fff}
.option-letter{font-weight:700}
.form-input,.form-select{width:100%;padding:12px;border:1px solid #888;font:inherit;background:#fff}
.form-note{color:#555;font-size:.95rem;margin-top:8px}
button,.error-btn{display:inline-block;font:700 1rem 'Source Sans 3',Arial,sans-serif;border:2px solid var(--blue);padding:12px 24px;cursor:pointer;text-decoration:none}
.submit-btn,.restart-btn{background:var(--blue);color:#fff}
.error-btn{background:#fff;color:var(--blue)}
.submit-btn{width:100%}
.result{display:none;border-top:4px solid var(--blue);background:var(--grey);padding:28px}
.result-title{margin-bottom:12px}
.result-description{margin-bottom:20px}
.error-actions{display:flex;flex-wrap:wrap;gap:12px}
footer{border-top:1px solid var(--line);margin-top:32px;padding-top:16px;font-size:.95rem}
a{color:var(--link)}
:focus-visible{outline:3px solid #f2b632;outline-offset:2px}
</style></head><body><div class="bar-top">Yale Young African Scholars</div>
<div class="container">
<header><h1>So, can you apply to YYAS 2027?</h1><p>Seven quick questions to check the rules, then five to see how you’d fit in.</p></header>
<ul class="dates"><li><strong>Apply by 20 January 2027, 11:59 PM ET.</strong> “I’ll do it tomorrow” has a limit, and this is it.</li><li><strong>Decisions by 20 March 2027.</strong> Refreshing your inbox hourly will not speed this up.</li></ul>
<p class="intro">Answer honestly.</p>
<div class="quiz-container" id="quiz"><h2 id="heading"></h2><br><div class="progress-bar"><div class="progress" id="bar"></div></div><div id="questions"></div><p id="warn" class="form-note" role="alert"></p><button class="submit-btn" id="go"></button></div>
<div class="result" id="result" aria-live="polite"></div>
<footer>This is an unofficial quiz, just for guidance. For official details, visit the <a href="https://africanscholars.yale.edu/admissions/eligibility" target="_blank" rel="noopener">official YYAS website</a>.</footer>
</div>
<script>
// Each option is [label, value]
const eligibility = [
 {q:'How old will you be on July 15, 2027?', type:'number', note:'You need to be 14–18 that day. '},
 {q:'Are you a citizen or permanent resident of an African country?', o:[['Yes, I am a citizen or permanent resident of an African country','yes'],['I am a refugee living in an African country','refugee'],['No, I am not a citizen, permanent resident, or refugee in an African country','no']], bad:['no'], why:'You must be a citizen, permanent resident or refugee in an African country'},
 {q:'Do you go to school in an African country right now?', o:[['Yes, homework and all','yes'],['No','no']], bad:['no'], why:'You must currently attend school in an African country'},
 {q:'What grade are you in?', o:[['10th Grade (or equivalent)','10'],['11th Grade (or equivalent)','11'],['Other (9th grade, 12th grade, final year, graduated, etc.)','other']], bad:['other'], why:'You must be in 10th or 11th grade (or equivalent)'},
 {q:'When do you finally get to burn the uniform? (Please don’t. When do you graduate?)', type:'select', o:[['Northern Hemisphere: May/June 2028','n28'],['Northern Hemisphere: May/June 2029','n29'],['Southern Hemisphere: November/December 2027','s27'],['Southern Hemisphere: November/December 2028','s28'],['Other (already graduated or a different timeline)','other']], bad:['other'], why:'Your graduation date is outside the accepted range'},
 {q:'Can you learn hard things entirely in English?', o:[['Yes, I am comfortable learning in English','yes'],['Somewhat, but I might struggle with complex academic topics','some'],['No, I’m not comfortable learning in English','no']], bad:['no'], why:'The program is taught in English'},
 {q:'Have you done YYAS or YYGS before?', o:[['No, I have never participated in YYAS or YYGS','no'],['Yes, I am a YYAS alumnus/a','yyas'],['Yes, I am a YYGS alumnus/a','yygs']], bad:['yyas','yygs'], why:'YYAS and YYGS alumni may not apply to YYAS', note:'YYAS alumni can still apply to YYGS if eligible.'}
];
const fit = [
 ['When you see a problem in your community, what’s your first instinct?','Wait for a hero. Any hero.','Discuss it in the family group chat','Think of creative ways to fix it','Start planning a project to address it'],
 ['Which of these excites you the most?','Learning new ideas from students across Africa','Gaining skills to apply to top universities','Discussing global challenges and solutions','All of it. I’m greedy like that.'],
 ['What’s your dream for the future?','To help people around me live better lives','To become a leader in my field','To make an impact beyond my country','I’m still figuring it out, but I’m open to opportunities!'],
 ['How do you feel about working with people from many cultures and backgrounds?','Slightly terrifying','I’m curious but a bit nervous','I love learning from others','That’s when I feel most inspired!'],
 ['How do you usually handle challenges in school or life?','I close the book and take a “short” nap','I start strong, then meet my phone','I keep pushing and learn from setbacks','I see every challenge as a chance to grow']
].map(([q,...o])=>({q, o:o.map((t,i)=>[t,'ABCD'[i]])}));
const results = {
 A:['🔍','You’re Still Exploring Your Path','You haven’t figured it all out. Good news: neither has anyone else your age, including the one with the colour-coded planner. YYAS is a solid place to explore.'],
 B:['🌟','You’re Curious and Motivated','You ask questions after the bell rings. Your classmates may not love it, but YYAS probably will.'],
 C:['💡','You’re a Future Changemaker','You see a problem and start sketching fixes, possibly on the back of your maths homework. That’s very YYAS.'],
 D:['🚀','You’re Already a Changemaker!','You probably have a project, a plan and a plan for the plan. Apply before 20 January, then take a nap.']
};
const $ = id => document.getElementById(id);
let stage, list, answers;
function start(s){
  stage=s; list=s==='e'?eligibility:fit; answers=[];
  $('quiz').style.display='block'; $('result').style.display='none'; $('warn').textContent=''; $('bar').style.width=0;
  $('heading').textContent=s==='e'?'Eligibility requirements':'Program fit';
  $('go').textContent=s==='e'?'Check eligibility':'See my results';
  $('questions').innerHTML=list.map((x,i)=>{
    const field = x.type==='number' ? `<input class="form-input" type="number" min="10" max="25" data-i="${i}" aria-label="${x.q}" placeholder="Enter your age">`
      : x.type==='select' ? `<select class="form-select" data-i="${i}" aria-label="${x.q}"><option value="">Select your graduation date</option>${x.o.map(([t,v])=>`<option value="${v}">${t}</option>`).join('')}</select>`
      : `<div class="options">${x.o.map(([t,v],j)=>`<div class="option" role="button" tabindex="0" aria-pressed="false" data-i="${i}" data-v="${v}"><span class="option-letter">${'ABCD'[j]}</span><span>${t}</span></div>`).join('')}</div>`;
    return `<div class="question"><div class="question-text"><span class="question-number">${i+1}</span><span>${x.q}</span></div>${field}${x.note?`<p class="form-note">${x.note}</p>`:''}</div>`;
  }).join('');
}
function progress(){ $('bar').style.width = list.filter((_,i)=>answers[i]).length/list.length*100+'%'; }
function pick(el){
  el.parentNode.querySelectorAll('.option').forEach(o=>{o.classList.toggle('selected',o===el); o.setAttribute('aria-pressed',o===el);});
  answers[el.dataset.i]=el.dataset.v; progress();
}
$('questions').addEventListener('click',e=>{const o=e.target.closest('.option'); if(o) pick(o);});
$('questions').addEventListener('keydown',e=>{if(e.target.matches('.option')&&(e.key==='Enter'||e.key===' ')){e.preventDefault(); pick(e.target);}});
$('questions').addEventListener('input',e=>{if(e.target.matches('input,select')){answers[e.target.dataset.i]=e.target.value; progress();}});
function show(icon,title,html){
  $('quiz').style.display='none'; const r=$('result'); r.style.display='block';
  r.innerHTML=`<h2 class="result-title">${title}</h2><div class="result-description">${html}</div><div class="error-actions"><button class="restart-btn">Start again</button><a class="error-btn secondary" href="https://africanscholars.yale.edu/admissions/eligibility" target="_blank" rel="noopener">Read official rules</a></div>`;
  r.querySelector('button').onclick=()=>{start('e'); scrollTo(0,0);};
  r.scrollIntoView({behavior:'smooth'});
}
$('go').onclick=()=>{
  if(list.some((_,i)=>!answers[i])){ $('warn').textContent='You skipped one. We saw that. Please answer every question.'; return; }
  if(stage==='e'){
    const reasons=list.map((x,i)=>x.bad&&x.bad.includes(answers[i])?x.why:null).filter(Boolean);
    const age=Number(answers[0]); if(age<14||age>18) reasons.unshift('You must be 14–18 years old on July 15, 2027');
    if(reasons.length) show('🧭','Not eligible for YYAS 2027',reasons.join('<br>')+'<br><br>Not the news you wanted, we know. It’s about the rules, not about you, and there are other programs worth exploring.');
    else { start('f'); $('quiz').scrollIntoView({behavior:'smooth'}); }
  } else {
    const n={A:0,B:0,C:0,D:0}; answers.forEach(a=>n[a]++);
    const top=Object.keys(n).reduce((a,b)=>n[b]>n[a]?b:a);
    show(...results[top]);
  }
};
start('e');
</script></body></html>
