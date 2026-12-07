from pathlib import Path
import re, subprocess

source_path = Path("/mnt/data/files/index.html")
src = source_path.read_text(encoding="utf-8")

# Refresh the visual design while keeping the original app's structure and data.
src = src.replace(
'''<div class="bar">
  <input id="q" type="search" placeholder="Поиск по названию и описанию…" autocomplete="off">
  <button id="add">+ Добавить</button>
</div>''',
'''<div class="bar">
  <input id="q" type="search" placeholder="Опишите ситуацию своими словами: «нашли траву», «украл телефон»…" autocomplete="off">
  <button id="add">＋ Добавить запись</button>
</div>
<div id="semantic" aria-live="polite"></div>'''
)

src = src.replace(
'''body{margin:0;background:var(--bg);color:var(--text);font:16px/1.5 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
main{max-width:760px;margin:0 auto;padding:1.5rem 1rem 3rem}
h1{margin:0;font-size:1.8rem;letter-spacing:-.03em}''',
'''body{margin:0;background:radial-gradient(ellipse at 10% 0%,color-mix(in srgb,var(--accent) 10%,var(--bg)),transparent 38%),var(--bg);color:var(--text);font:16px/1.55 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
main{max-width:820px;margin:0 auto;padding:2rem 1rem 3rem}
h1{margin:0;font-size:2rem;letter-spacing:-.04em}'''
)

src = src.replace(
'''.heading{display:flex;justify-content:space-between;align-items:center;gap:1rem;margin-bottom:1rem}''',
'''.heading{display:flex;justify-content:space-between;align-items:center;gap:1rem;margin-bottom:1.25rem;padding:1.1rem 1.2rem;background:var(--card);border:1px solid var(--line);border-radius:18px;box-shadow:0 8px 28px #00000008}'''
)

src = src.replace(
'''.bar{display:flex;gap:.5rem;flex-wrap:wrap;margin-bottom:.75rem}''',
'''.bar{display:flex;gap:.6rem;flex-wrap:wrap;margin-bottom:.8rem}
.bar input{min-height:50px;border-radius:13px;padding-inline:1rem}
.bar button{border-radius:13px;padding:.7rem 1.1rem;font-weight:650}
.semantic-box{background:var(--card);border:1px solid color-mix(in srgb,var(--accent) 55%,var(--line));border-radius:16px;padding:1rem 1.1rem;margin:0 0 1rem;box-shadow:0 8px 24px #00000008}
.semantic-title{font-weight:750;margin-bottom:.55rem}
.semantic-subtitle{font-size:.82rem;color:var(--muted);margin:-.25rem 0 .45rem}
.semantic-hit{display:flex;justify-content:space-between;align-items:center;gap:.8rem;padding:.65rem 0;border-top:1px solid var(--line)}
.semantic-hit small{display:block;color:var(--muted);font-size:.82rem}
.semantic-hit button{white-space:nowrap;padding:.45rem .8rem;font-size:.86rem}
.semantic-note{font-size:.76rem;color:var(--muted);margin-top:.55rem}
.semantic-empty{font-size:.88rem;color:var(--muted);padding:.5rem 0}
.item{border-radius:15px;padding:1.05rem 1.1rem;box-shadow:0 5px 18px #00000006}
.item h3{font-size:1.05rem;line-height:1.35}
.item p{line-height:1.6}
.chip{border-radius:999px;padding:.38rem .9rem}
form{border-radius:16px;box-shadow:0 8px 24px #00000008}
button{transition:filter .15s,transform .15s}
button:hover{filter:brightness(1.04)}
button:active{transform:translateY(1px)}'''
)

# Add a robust phrase-and-stem matcher. It deliberately presents multiple candidates.
marker = "function render(){"
matcher = r'''
// Поиск по смыслу: разговорные фразы, синонимы и частые формы слов.
const SEMANTIC_RULES = [
 {n:'112',p:100,why:'Сбыт, передача, производство или пересылка наркотиков',groups:[
  ['продавал наркот','продал наркот','сбыт наркот','торговал наркот','распространял наркот','продавал заклад','продал заклад','делал заклад','разложил заклад','закладчик','передал наркот','пересылал наркот','изготовил наркот','варил наркот','производил наркот'],
  ['продавал трав','продал трав','продавал порош','продал порош','продавал таблетки']
 ]},
 {n:'114',p:96,why:'Выращивание наркосодержащих растений',groups:[
  ['выращивал коноп','вырастил коноп','растил коноп','выращивал марихуан','вырастил марихуан','плантация коноп','грядка коноп','растил траву на продажу']
 ]},
 {n:'113',p:95,why:'Уговоры или принуждение к употреблению наркотиков',groups:[
  ['склонял к употреб','заставлял употреб','уговаривал употреб','подбивал употреб','вовлекал в употреб','предлагал попробовать наркот','дал наркот чтобы попробовал']
 ]},
 {n:'115',p:94,why:'Организация места или предоставление помещения для употребления',groups:[
  ['наркопритон','притон','квартира для употреб наркот','давал помещение для употреб','организовал место для употреб']
 ]},
 {n:'111',p:86,why:'Хранение наркотиков без цели сбыта',groups:[
  ['нашли наркот','нашли трав','нашли марихуан','нашли гашиш','нашли меф','нашли кокс','нашли порош','нашли таблетки','хранил наркот','хранение наркот','при себе наркот','для личного употреб','для себя наркот','купил наркот для себя','купил трав для себя','лежал пакетик с трав','пакетик с порош','с собой была трава','с собой был порош','употреблял наркот','закладка для себя','нашли закладку'],
  ['марихуана','гашиш','мефедрон','кокаин','амфетамин','героин','каннабис','шишки','наркотик']
 ]},
 {n:'72',p:94,why:'Смерть наступила по неосторожности',groups:[
  ['случайно убил','не хотел убивать','по неосторожности умер','смерть по неосторожности','нечаянно причинил смерть','сбил насмерть']
 ]},
 {n:'71',p:92,why:'Причинение смерти при превышении пределов необходимой обороны или задержания',groups:[
  ['превысил самооборону и убил','убил при самообороне','при защите убил','превысил пределы обороны']
 ]},
 {n:'70',p:84,why:'Умышленное убийство',groups:[
  ['убил','убийство','лишил жизни','зарезал','застрелил','задушил','умышленно лишил жизни','насмерть избил']
 ]},
 {n:'76',p:93,why:'Угроза убийством или причинением тяжкого вреда',groups:[
  ['угрожал убить','угроза убийством','сказал что убьет','обещал убить','угрожал расправ','напугал что зарежет']
 ]},
 {n:'75',p:90,why:'Систематические побои или причинение физических/психических страданий',groups:[
  ['истязал','издевался и бил','регулярно избивал','постоянно бил','мучил человека']
 ]},
 {n:'73',p:82,why:'Причинение вреда здоровью',groups:[
  ['избил','побил','сломал нос','нанес вред здоров','телесные поврежд','синяки и ушибы','перелом','ударил и причинил','нанес побои']
 ]},
 {n:'87',p:88,why:'Тайное хищение чужого имущества',groups:[
  ['украл','стащил','своровал','тайно забрал','вынес из магазин','взял чужой телефон','украли телефон','кража']
 ]},
 {n:'88',p:88,why:'Хищение или получение имущества путём обмана',groups:[
  ['мошеннич','развел на деньги','обманул и забрал','обманом получил','обманул чтобы перевели','фальшивый сайт и деньги','кинул на деньги']
 ]},
 {n:'89',p:86,why:'Присвоение или растрата доверенного имущества',groups:[
  ['присвоил чуж','растра','потратил доверенные деньги','не вернул вверенное','забрал деньги которые доверили']
 ]},
 {n:'90',p:87,why:'Открытое хищение чужого имущества',groups:[
  ['ограбил','отобрал силой','вырвал из рук','открыто похитил','сорвал цепочку','вырвал сумку']
 ]},
 {n:'91',p:88,why:'Нападение с целью хищения с опасным насилием или угрозой',groups:[
  ['разбой','напал с ножом и забрал','угрожал оружием и забрал','напал и отобрал деньги']
 ]},
 {n:'92',p:88,why:'Требование имущества или денег под угрозой',groups:[
  ['вымогал','требовал деньги под угроз','шантажировал ради денег','вымогательство','требовал перевести деньги иначе']
 ]},
 {n:'79',p:91,why:'Похищение человека',groups:[
  ['похитил человека','увез против воли','насильно посадил в машину','схватил и увез','похищение человека']
 ]},
 {n:'80',p:86,why:'Незаконное лишение свободы без похищения',groups:[
  ['запер и не выпускал','не давал уйти','удерживал против воли','закрыл в комнате','связал и держал','не выпускал из квартиры']
 ]},
 {n:'93',p:88,why:'Угон транспорта без цели хищения',groups:[
  ['угнал машину покататься','взял чужую машину покататься','угнал автомобиль','угон машины']
 ]},
 {n:'94',p:86,why:'Умышленное уничтожение или повреждение имущества',groups:[
  ['разбил чужую машину','поджег чужое имущество','сломал чужую вещь','разбил витрину','испортил чужое имущество']
 ]}
];
function normalizeMeaning(s){
 return (s||'').toLocaleLowerCase('ru').replace(/ё/g,'е')
  .replace(/[«»"'.,!?()[\]{}:;—–]/g,' ').replace(/\s+/g,' ').trim();
}
function semanticMatches(raw){
 const q=normalizeMeaning(raw);
 if(q.length<3)return [];
 const found=[];
 for(const rule of SEMANTIC_RULES){
  let score=0, matched='';
  for(const group of rule.groups){
   for(const phrase of group){
    const p=normalizeMeaning(phrase);
    if(q.includes(p) && rule.p>score){score=rule.p;matched=phrase;}
   }
  }
  if(score){
   const re=new RegExp('^Ст\\\\.\\\\s*'+rule.n+'(?:\\\\.|\\\\s)');
   const article=items.find(i=>(i.k||'УК')==='УК' && re.test(i.t));
   if(article)found.push({article,score,why:rule.why,matched});
  }
 }
 return found.sort((a,b)=>b.score-a.score).slice(0,5);
}
function renderSemantic(){
 const el=$('semantic'), raw=$('q').value;
 const hits=semanticMatches(raw);
 if(!raw.trim()){el.innerHTML='';return}
 if(!hits.length){
  el.innerHTML='<div class="semantic-empty">Пока не нашёл уверенного совпадения по смыслу. Попробуйте описать, что произошло, другими словами.</div>';
  return;
 }
 el.innerHTML='<div class="semantic-box"><div class="semantic-title">Возможные статьи по смыслу</div><div class="semantic-subtitle">Подобрал по вашей формулировке — проверьте обстоятельства дела</div>'+
 hits.map(({article,why})=>'<div class="semantic-hit"><div><strong>'+esc(article.t)+'</strong><small>'+esc(why)+'</small></div><button type="button" data-semantic="'+article.id+'">Показать</button></div>').join('')+
 '<div class="semantic-note">Это предварительные подсказки по словам, а не юридическая квалификация. Точная статья и часть зависят от обстоятельств.</div></div>';
}
'''
src = src.replace(marker, matcher + "\n" + marker)

# Trigger suggestions as the user types, even when the ordinary title search finds nothing.
src = src.replace(
''' $('summary').textContent=`Найдено: ${res.length} · Всего в разделе: ${pool.length}`;''',
''' renderSemantic();
 $('summary').textContent=`Найдено: ${res.length} · Всего в разделе: ${pool.length}`;'''
)

src = src.replace(
'''$('q').oninput=render;''',
'''$('q').oninput=render;
$('semantic').onclick=e=>{
 const id=Number(e.target.dataset.semantic);
 if(!id)return;
 const article=items.find(i=>i.id===id);
 if(!article)return;
 code=article.k||'УК';cat='Все';$('q').value=article.t;render();
};'''
)

# Add a compact "clear search" behavior on Escape.
src = src.replace(
'''$('q').oninput=render;''',
'''$('q').oninput=render;
$('q').onkeydown=e=>{if(e.key==='Escape'){$('q').value='';render();}};'''
)

out = Path("/mnt/data/index_smart_spravochnik.html")
out.write_text(src, encoding="utf-8")

# Validate JavaScript syntax.
script_match = re.search(r"<script>([\\s\\S]*?)</script>", src)
if not script_match:
    raise RuntimeError("Не найден блок JavaScript")
js_path = Path("/mnt/data/_validate_spravochnik.js")
js_path.write_text(script_match.group(1), encoding="utf-8")
check = subprocess.run(["node", "--check", str(js_path)], capture_output=True, text=True)
js_path.unlink(missing_ok=True)
if check.returncode != 0:
    raise RuntimeError("Ошибка проверки JavaScript: " + check.stderr[:3000])

print(f"Готово: {out.name}")
print(f"Размер: {out.stat().st_size:,} байт")
print("JavaScript: синтаксическая проверка пройдена")
print(f"Правил смыслового подбора: {len(SEMANTIC_RULES)}")
