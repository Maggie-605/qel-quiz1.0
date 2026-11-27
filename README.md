[index.html](https://github.com/user-attachments/files/35516197/index.html)
# qel-quiz1.0<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>QEL史料综合测试卷（精简版）</title>
<style>
*{box-sizing:border-box;margin:0;padding:0;font-family:system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial}
body{max-width:860px;margin:16px auto;padding:0 12px;background:#f7f8fa;color:#222;line-height:1.65}
h1{font-size:22px;margin:12px 0 6px}
.desc{color:#555;margin-bottom:20px;font-size:14px}
.stat{background:#eef2f7;padding:8px 12px;border-radius:8px;margin:12px 0;font-size:14px}
section{margin:24px 0}
h2{font-size:18px;margin:16px 0 10px}
.q-block{background:#fff;border-radius:10px;padding:14px;margin:12px 0;box-shadow:0 1px 3px #00000014}
.q-title{margin-bottom:10px}
.opt{margin:6px 0;cursor:pointer}
.fill-input{width:100%;padding:8px;border:1px solid #ccc;border-radius:6px;margin:6px 0;font-size:15px}
.textarea-ans{width:100%;min-height:140px;padding:8px;border:1px solid #ccc;border-radius:6px;margin:6px 0;font-size:15px;resize:vertical}
.answer-area{margin-top:10px;padding:10px;background:#ecf3ff;border-radius:8px;color:#004099;display:none;white-space:pre-wrap}
.score-tag{font-size:12px;color:#888;font-weight:normal}
.btn-wrap{margin:30px 0;text-align:center}
button{padding:10px 22px;font-size:16px;border:none;border-radius:8px;background:#2563eb;color:#fff;cursor:pointer}
button:active{background:#1d4ed8}
</style>
</head>
<body>
<h1>QEL史料综合测试卷（精简版）</h1>
<div class="desc">满分100分｜选择题20题，每题2分，共40分；填空题5题，每题4分，共20分；大题1道，40分<br>交卷后显示选择题得分及全部参考答案，填空、大题为主观题，请对照答案自行批改。</div>
<div class="stat">题目总数：26 道｜作答完成后点击交卷</div>

<section>
<h2>一、单项选择题（共20小题，每小题2分，共40分）</h2>
<div id="list-single"></div>
</section>

<section>
<h2>二、填空题（共5小题，每小题4分，共20分）</h2>
<div id="list-fill"></div>
</section>

<section>
<h2>三、大题（共1小题，40分）</h2>
<div id="list-essay"></div>
</section>

<div class="btn-wrap">
<button id="submitBtn">交卷查看分数与参考答案</button>
</div>

<script>
const quizData = {
  single:[
    {id:1,title:"下列哪一项不属于咚、任冷战的原因（）",opts:["A.健身房事变","B.生日事变","C.红色高跟鞋事件","D.换健身房矛盾"],ans:"C",score:2},
    {id:2,title:"咚咚给任刷什么礼物用来求和好（）",opts:["A.跑车","B.椰子水","C.飞机","D.火箭"],ans:"B",score:2},
    {id:3,title:"“再探再报”是谁让小锁去打探咚任二人现状（）",opts:["A.无痕","B.纯爷","C.太子","D.明哥"],ans:"A",score:2},
    {id:4,title:"“你7.3过生日没叫我但是我9.5过生日叫你了啊！”该梗和哪位人物相关（）",opts:["A.竹爷爷","B.太子","C.芷田","D.诚c"],ans:"A",score:2},
    {id:5,title:"太子比赛时期私信女网红，女网红给的回复是（）",opts:["A.可以一起玩","B.没时间","C.不打","D.我只和熟人玩"],ans:"C",score:2},
    {id:6,title:"狼榜规则：只要不帮太子说话就会被谁打成狼（）",opts:["A.wwx","B.dmls","C.zzn","D.明哥"],ans:"C",score:2},
    {id:7,title:"弹幕问wwx吃的什么，wwx的经典回复（）",opts:["A.我吃的云饺","B.知道我吃的是饺子就行了","C.袁记云饺很好吃","D.我没有吃饭"],ans:"B",score:2},
    {id:8,title:"“春恩凤鸾车花鸟使”，花鸟使是谁的专属戏称，职责挑选太子女朋友（）",opts:["A.纯爷","B.明哥","C.野桃","D.qc"],ans:"B",score:2},
    {id:9,title:"“四百双绣花鞋”，该梗指代（）",opts:["A.四百个粉丝应援","B.纯爷遭遇四百多条黑热搜","C.比赛四百击杀","D.四百条弹幕攻击太子"],ans:"B",score:2},
    {id:10,title:"太子被戏称“青贝尔”，该外号的灵感来自哪位演员（）",opts:["A.陈赫","B.包贝尔","C.贝尔","D.文婧"],ans:"B",score:2},
    {id:11,title:"“菜市场也是市场”用来反驳谁没有市场的说法（）",opts:["A.竹爷爷、吒宝","B.无痕、小锁","C.太子、丘丘","D.纯爷、33"],ans:"A",score:2},
    {id:12,title:"任和咚咚双排，咚咚大喊还没下播，任落荒而逃，响起的BGM是（）",opts:["A.会不会","B.红色高跟鞋","C.流星雨","D.天鹅湖"],ans:"B",score:2},
    {id:13,title:"“pel竞女一”指的是谁女装名场面（）",opts:["A.无痕","B.小锁","C.野桃","D.qc"],ans:"B",score:2},
    {id:14,title:"不属于桃痕锁大三角关系描述的是（）",opts:["A.桃痕双子星同年同月同日生","B.痕锁包办婚姻先婚后爱","C.桃锁现任队友","D.桃痕是官方认定夫妻"],ans:"D",score:2},
    {id:15,title:"hhyq第六期，谁公开表白，专门提名33“我有更好的，兄弟三三和老板”（）",opts:["A.太子","B.纯爷","C.无痕","D.咚咚"],ans:"B",score:2},
    {id:16,title:"“电棍理论”是谁提出：拿电棍站选手身后，打得不好直接电（）",opts:["A.竹爷爷","B.吒宝","C.纯爷","D.明哥"],ans:"B",score:2},
    {id:17,title:"太子心结卡1经典台词“你太体面了，他们都觉得我不体面”，该台词是谁的心结（）",opts:["A.太子","B.丘丘","C.33","D.纯爷"],ans:"A",score:2},
    {id:18,title:"“一起去看流星雨”这个梗描写训练赛什么景象（）",opts:["A.信号枪漫天飞","B.迫击炮漫天飞","C.手雷漫天飞","D.空投接连落地"],ans:"B",score:2},
    {id:19,title:"“兵跪神速”梗，丘丘下跪是为了争夺什么（）",opts:["A.首发资格","B.免费语音包","C.微博开屏","D.世界赛名额"],ans:"B",score:2},
    {id:20,title:"“报备尔”梗，核心含义是（）",opts:["A.所有人玩小游戏都要报备，只许州官放火不许百姓点灯","B.打比赛必须提前报备阵容","C.ob其他主播必须报备联盟","D.发微博内容要报备审核"],ans:"A",score:2}
  ],
  fill:[
    {id:21,title:"1. 狼榜事件之后网友玩梗：________，谁能想到zzn列狼榜会有人争抢上榜。",ans:["狼榜爆改英雄榜"],score:4},
    {id:22,title:"2. pel竞女一是________女装名场面，无痕看得疯狂喝水，被叫做饮水机无痕。",ans:["小锁"],score:4},
    {id:23,title:"3. 吒宝提出著名________理论：拿电棍站选手身后，打得不好直接电。",ans:["电棍"],score:4},
    {id:24,title:"4. ________法力无边：锦鲤替补上场快速成盒，TJB成功吃鸡。",ans:["锦鲤祭天"],score:4},
    {id:25,title:"5. 蛭禁诚：诚c开启两大禁令，一是ob需要报备，二是________需要报备。",ans:["玩小游戏"],score:4}
  ],
  essay:[
    {id:26,title:"（40分）列举文档里面太子的3个心结相关梗，并分别简要说明。",ans:"评分要点（任选3个，每个约13分，答满3个即给满分40分）：\n1. 心结卡1.0：太子心结台词“你太体面了，他们都觉得我不体面”；\n2. 心结卡2.0：太子心结台词“你被迫给我道歉三次，我觉得你不诚恳”；\n3. 世袭蛭：丘丘与太子“对方太体面”的心结可以世袭；\n4. 蛭有千千结：调侃太子心结数量数不胜数。",score:40}
  ]
};

let submitted = false;

const sWrap = document.getElementById('list-single');
quizData.single.forEach((q,idx)=>{
  const div = document.createElement('div');div.className='q-block';
  div.innerHTML = `<div class="q-title">${idx+1}. ${q.title} <span class="score-tag">（${q.score}分）</span></div>`;
  q.opts.forEach((opt)=>{
    div.innerHTML += `<div class="opt"><label><input type="radio" name="s${q.id}" value="${opt.charAt(0)}"> ${opt}</label></div>`;
  });
  div.innerHTML += `<div class="answer-area" id="sa${q.id}">参考答案：${q.ans}</div>`;
  sWrap.appendChild(div);
});

const fWrap = document.getElementById('list-fill');
quizData.fill.forEach((q)=>{
  const div = document.createElement('div');div.className='q-block';
  let html = `<div class="q-title">${q.title} <span class="score-tag">（${q.score}分）</span></div>`;
  q.ans.forEach(()=>{
    html += `<input class="fill-input" data-fid="${q.id}" placeholder="填写答案">`;
  });
  html += `<div class="answer-area" id="fa${q.id}">参考答案：${q.ans.join('')}</div>`;
  div.innerHTML = html;
  fWrap.appendChild(div);
});

const eWrap = document.getElementById('list-essay');
quizData.essay.forEach(q=>{
  const div = document.createElement('div');div.className='q-block';
  div.innerHTML = `
  <div class="q-title">${q.title}</div>
  <textarea class="textarea-ans" data-eid="${q.id}" placeholder="在此分点作答"></textarea>
  <div class="answer-area" id="ea${q.id}">参考答案：\n${q.ans}</div>
  `;
  eWrap.appendChild(div);
});

document.getElementById('submitBtn').onclick=()=>{
  if(submitted) return;
  submitted=true;
  let score=0;
  quizData.single.forEach(q=>{
    const sel = document.querySelector(`input[name="s${q.id}"]:checked`);
    const ansDom = document.getElementById(`sa${q.id}`);ansDom.style.display='block';
    if(sel && sel.value === q.ans.charAt(0)) score += q.score;
  });
  quizData.fill.forEach(q=>{document.getElementById(`fa${q.id}`).style.display='block';});
  quizData.essay.forEach(q=>{document.getElementById(`ea${q.id}`).style.display='block';});
  alert(`交卷完成！选择题得分：${score} / 40\n填空题、大题为主观题，请对照页面参考答案自行批改算出完整总分（满分100）。`);
};
</script>
</body>
</html>
