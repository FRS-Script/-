<!doctype html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>مستر رعب</title>
<link href="https://fonts.googleapis.com/css2?family=Rakkas&family=Tajawal:wght@400;800&display=swap" rel="stylesheet">
<style>
*{box-sizing:border-box;margin:0}
html{color-scheme:dark;background:#07081a;scroll-behavior:smooth}
body{font-family:Tajawal,Tahoma,sans-serif;color:#e9e1d3;line-height:1.9;padding:0 18px 32px}
main{max-width:460px;margin:auto}
header{text-align:center;padding:14px 0 18px}
header img{display:block;width:100%;border-radius:14px;border:1px solid #3a1519;margin-bottom:10px}
h2{font-family:Rakkas,serif;font-weight:400;font-size:2rem;color:#e4444a;margin:40px 0 8px;border-bottom:1px solid #3a1519}
nav{display:grid;grid-template-columns:1fr 1fr;gap:10px}
nav a{display:block;padding:14px;text-align:center;font-weight:800;color:inherit;text-decoration:none;border:1px solid #6e151c;border-radius:12px;background:#160d0f}
nav a:active,nav a:hover{background:#8b0a12}
details{margin-top:10px;padding:12px 16px;background:#e9e1d3;color:#1c1210;border-radius:4px}
summary{font-weight:800;cursor:pointer}
button{width:100%;margin-top:10px;padding:13px;font:800 1.05rem Tajawal,sans-serif;color:#fff;background:#8b0a12;border:0;border-radius:12px;cursor:pointer}
footer{text-align:center;margin-top:40px;color:#7d7270;font-size:.85rem}
</style>
</head>
<body>
<main>
<header>
<img src="channel.jpg" alt="مستر رعب MR. HORROR">
<p>قصص رعب على أجزاء… تابع إذا تجرأت</p>
</header>
<nav>
<a href="https://youtube.com/@mr_horror2026" target="_blank" rel="noopener">اليوتيوب</a>
<a href="https://www.tiktok.com/@feras_fes" target="_blank" rel="noopener">التيك توك</a>
<a href="https://discord.gg/pvamUbCndd" target="_blank" rel="noopener">الديسكورد</a>
<a href="https://frs-script.github.io/Mr.-Horror-Mysteries/" target="_blank" rel="noopener">الألغاز</a>
</nav>
<h2>مكتبة القصص</h2>
<div id="lib"></div>
<h2>اختر مصيرك</h2>
<p id="st"></p>
<div id="ch"></div>
<footer>© 2026 مستر رعب</footer>
</main>
<script>
// أضف قصصك هنا: العنوان ثم أجزاء القصة
const stories=[
['الطَّرقة',[
'الساعة ٣ الفجر سمعت ثلاث طرقات على باب غرفتي. قلت: مين؟ رد صوت أمي: افتح. وقبل لا ألمس المقبض وصلتني رسالة منها: «إحنا برا البيت».',
'سحبت يدي. المقبض بدأ يتحرك لحاله، والصوت قال بهدوء: ليش صدقت الرسالة؟']]
];
for(const [title,parts] of stories){
const h=document.createElement('h3');h.textContent=title;lib.append(h);
parts.forEach((text,i)=>{
const d=document.createElement('details'),s=document.createElement('summary');
s.textContent='الجزء '+(i+1);d.append(s,text);lib.append(d)})}
const S={
a:['صحيت في بيت مهجور وتسمع خطوات فوقك.',['أطلع الدرج','b'],['أنزل القبو','c']],
b:['قدامك مراية، وانعكاسك يبتسم وأنت ما تبتسم.',['أغطي المراية','d'],['أكلمه','e']],
c:['في القبو جوال يرن، والمتصل رقمك أنت.',['أرد','e'],['أهرب من الشباك','d']],
d:['نجوت… هالمرة.',['أعيد القصة','a']],
e:['قال بصوتك: «الحين دوري أطلع». انتهيت.',['أعيد القصة','a']]};
function go(k){const[text,...o]=S[k];st.textContent=text;
ch.replaceChildren(...o.map(([l,n])=>{const b=document.createElement('button');b.textContent=l;b.onclick=()=>go(n);return b}))}
go('a');
</script>
</body>
</html>
