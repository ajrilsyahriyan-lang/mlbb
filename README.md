<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Gudang Hero MLBB: Counter &amp; Build Item</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Chakra+Petch:wght@500;700&family=Inter:wght@400;500;600&display=swap">
<style>
:root{--bg:#f1f3fa;--card:#fff;--tx:#12162a;--mu:#5d667f;--bd:#dde1ee;--ac:#b7791f;--acbg:#fff4d6;--hd:#f1f3fa;--ok:#0e9f6e;--bad:#e11d48;--sh:0 8px 28px rgba(30,40,90,.12);
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0b0e1c;--card:#141935;--tx:#eef0fa;--mu:#98a0bf;--bd:#262d52;--ac:#f5c451;--acbg:#2a2410;--hd:#0b0e1c;--sh:0 8px 28px rgba(0,0,0,.45)}}
:root[data-theme="dark"]{--bg:#0b0e1c;--card:#141935;--tx:#eef0fa;--mu:#98a0bf;--bd:#262d52;--ac:#f5c451;--acbg:#2a2410;--hd:#0b0e1c;--sh:0 8px 28px rgba(0,0,0,.45)}
*{box-sizing:border-box}
html{scroll-padding-top:calc(72px + env(safe-area-inset-top,0px));scroll-behavior:smooth}
body{margin:0;background:var(--bg);color:var(--tx);font:400 16px/1.55 Inter,system-ui,sans-serif}
h1,h2,h3,.f{font-family:"Chakra Petch",Inter,system-ui,sans-serif}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);background:var(--hd);z-index:10}
header{position:sticky;top:env(safe-area-inset-top,0px);z-index:9;background:var(--hd);border-bottom:1px solid var(--bd);display:flex;align-items:center;gap:16px;padding:12px 20px}
header b{font:700 20px "Chakra Petch",sans-serif;margin-right:auto}
header a{color:var(--mu);text-decoration:none;font-weight:500}header a:hover{color:var(--tx)}
button{font:inherit;color:inherit;cursor:pointer}
:focus-visible{outline:2px solid var(--ac);outline-offset:2px}
.wrap{max-width:1120px;margin:0 auto;padding:0 20px}
.top{padding:56px 0 28px}
.top h1{font-size:clamp(34px,6vw,60px);line-height:1.05;margin:0 0 14px;max-width:16ch}
.top p{color:var(--mu);max-width:56ch;margin:0 0 22px}
.tb{display:flex;gap:10px;flex-wrap:wrap}
input[type=search]{flex:1 1 260px;padding:13px 16px;border-radius:12px;border:1px solid var(--bd);background:var(--card);color:var(--tx);font:inherit}
.btn{padding:12px 18px;border-radius:12px;border:1px solid var(--bd);background:var(--card)}
.btn.on{background:var(--ac);color:#17120a;border-color:var(--ac);font-weight:600}
.tabs{display:flex;gap:8px;flex-wrap:wrap;margin:18px 0 22px}
.tab{padding:8px 16px;border-radius:99px;border:1px solid var(--bd);background:var(--card);font-weight:500}
.tab.on{background:var(--tx);color:var(--bg)}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(210px,1fr));gap:14px}
.card{position:relative;background:var(--card);border:1px solid var(--bd);border-radius:16px;padding:16px;text-align:left;cursor:pointer;display:block;width:100%}
.card:hover{box-shadow:var(--sh);border-color:var(--c,var(--ac))}
.av{position:relative;overflow:hidden;display:grid;place-items:center;width:52px;height:52px;border-radius:14px;background:var(--c);color:#10131f;font:700 26px "Chakra Petch",sans-serif}
.card h3{margin:12px 0 2px;font-size:19px}
.mu{color:var(--mu);font-size:14px}
.star{position:absolute;top:10px;right:10px;border:0;background:none;font-size:20px;color:var(--mu);padding:4px}
.star.on{color:var(--ac)}
.d{display:inline-block;margin-top:10px;font-size:12px;font-weight:600;padding:2px 10px;border-radius:99px;background:var(--acbg);color:var(--ac)}
section{padding:44px 0}
h2{font-size:clamp(26px,4vw,36px);margin:0 0 8px}
.pk{display:grid;grid-template-columns:1fr 1fr;gap:20px;margin-top:20px}
@media(max-width:760px){.pk{grid-template-columns:1fr}}
.pan{background:var(--card);border:1px solid var(--bd);border-radius:18px;padding:18px}
.pan h3{margin:0 0 12px;font-size:18px}
.chips{display:flex;flex-wrap:wrap;gap:8px}
.chip{padding:6px 12px;border-radius:99px;border:1px solid var(--bd);background:var(--bg);font-size:14px}
.chip.on{background:var(--bad);border-color:var(--bad);color:#fff}
.chip.go:hover{border-color:var(--ac)}
.rec{display:flex;gap:12px;align-items:center;padding:10px 0;border-top:1px solid var(--bd)}
.rec:first-of-type{border-top:0}
.rec .av{width:44px;height:44px;font-size:20px;flex:none}
.sc{margin-left:auto;font:700 20px "Chakra Petch";color:var(--ok)}
.empty{color:var(--mu)}
.av img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover}
#en{max-height:380px;overflow:auto}
#m{position:fixed;inset:0;background:rgba(5,8,20,.65);display:none;align-items:flex-start;justify-content:center;padding:calc(24px + env(safe-area-inset-top,0px)) 16px 24px;overflow:auto;z-index:20}
#m.open{display:flex}
.box{background:var(--card);border-radius:22px;max-width:640px;width:100%;padding:24px;border:1px solid var(--bd);box-shadow:var(--sh)}
.hh{display:flex;gap:16px;align-items:center}
.hh h2{margin:0}
.x{margin-left:auto;border:0;background:var(--bg);width:38px;height:38px;border-radius:99px;font-size:18px}
.box h4{margin:22px 0 8px;font-size:16px;font-family:"Chakra Petch",sans-serif}
.items{list-style:none;padding:0;margin:0;display:grid;grid-template-columns:repeat(auto-fill,minmax(180px,1fr));gap:8px}
.items li{display:flex;gap:10px;align-items:center;padding:9px 12px;border-radius:12px;background:var(--bg);border:1px solid var(--bd);font-size:14px}
.items i{font-style:normal;font-weight:700;color:var(--ac);width:16px}
.kv{display:flex;gap:8px;flex-wrap:wrap;margin-top:6px}
.kv span{padding:4px 12px;border-radius:10px;background:var(--bg);border:1px solid var(--bd);font-size:14px}
.cn .chip{border-color:var(--bad)}
.st .chip{border-color:var(--ok)}
footer{padding:28px 0 48px;color:var(--mu);font-size:14px;border-top:1px solid var(--bd)}
.card,.tab,.chip,.btn,.star,.x{transition:transform .18s,box-shadow .2s,background-color .2s,border-color .2s}
.card:hover{transform:translateY(-4px)}
.tab:hover,.chip:hover,.btn:hover{transform:translateY(-1px)}
.card:active,.tab:active,.chip:active,.btn:active{transform:scale(.95)}
.pop{animation:pop .4s cubic-bezier(.3,1.6,.5,1)}
.grid.an .card{animation:in .4s backwards;animation-delay:calc(var(--i)*22ms)}
.items li,.rec{animation:in .35s backwards}
.items li{animation-delay:calc(var(--i)*70ms)}
#m.open{animation:fade .2s}
.box.rise{animation:rise .32s cubic-bezier(.2,.8,.2,1)}
@keyframes in{from{opacity:0;transform:translateY(10px)}}
@keyframes pop{40%{transform:scale(1.2)}}
@keyframes fade{from{opacity:0}}
@keyframes rise{from{opacity:0;transform:translateY(24px) scale(.96)}}
@media(prefers-reduced-motion:reduce){html{scroll-behavior:auto}*{animation:none!important;transition:none!important}}
.card,.tab,.chip,.btn,.star,.x{transition:transform .45s cubic-bezier(.22,1,.36,1),box-shadow .4s,background-color .3s,border-color .3s,color .3s;will-change:transform}
.card:active,.tab:active,.chip:active,.btn:active{transition-duration:.12s}
.pop{animation-duration:.6s;animation-timing-function:cubic-bezier(.22,1,.36,1)}
.box.rise{animation-duration:.55s;animation-timing-function:cubic-bezier(.22,1,.36,1)}
.items li,.rec{animation-duration:.55s;animation-timing-function:cubic-bezier(.22,1,.36,1)}
@keyframes pop{0%{transform:scale(.88)}50%{transform:scale(1.1)}100%{transform:scale(1)}}
@keyframes in{from{opacity:0;transform:translateY(16px)}}
::view-transition-group(*){animation-duration:.5s;animation-timing-function:cubic-bezier(.22,1,.36,1)}
::view-transition-old(root),::view-transition-new(root){animation-duration:.3s}
#m.out{opacity:0;transition:opacity .25s ease}
#m.out .box{transform:translateY(18px) scale(.97);transition:transform .25s ease}
.av{background:linear-gradient(135deg,var(--c),var(--c2,var(--c)));color:#fff;text-shadow:0 2px 8px rgba(0,0,0,.35)}
.rg{position:absolute;right:6px;bottom:4px;font-size:14px;z-index:1;text-shadow:0 1px 3px rgba(0,0,0,.5)}
.card .av{width:100%;height:112px;font-size:44px}
.hh .av{width:84px;height:84px;font-size:40px;border-radius:20px;flex:none}
.rec .rg{display:none}
.av img{object-position:50% 18%}
</style>
</head>
<body>
<header>
<b>Gudang Hero MLBB</b>
<a href="#heroes">Hero</a><a href="#picker">Counter Picker</a>
<button class="btn" id="th" aria-label="Ganti tema">Tema</button>
</header>
<main class="wrap">
<div class="top">
<h1>Pilih hero, baca counter, racik build.</h1>
<p>133 hero dari enam role, lengkap dengan hero yang menjadi counternya, hero yang kuat dilawan, urutan item, emblem, dan battle spell.</p>
<div class="tb">
<input type="search" id="q" placeholder="Cari hero, contoh: Lancelot" aria-label="Cari hero">
<button class="btn" id="fv">Favorit saya</button>
<label class="btn" for="pf" style="cursor:pointer">Impor foto hero</label><input type="file" id="pf" accept="image/*" multiple hidden><span class="mu" id="pn"></span>
</div>
</div>
<section id="heroes" style="padding-top:8px">
<div class="tabs" id="tabs"></div>
<div class="grid" id="grid"></div>
</section>
<section id="picker">
<h2>Counter Picker</h2>
<p class="mu">Ketuk hero lawan yang sudah di-pick (maksimal 5). Rekomendasi counter muncul di sebelah kanan, diurutkan dari yang paling banyak menahan hero lawan.</p>
<div class="pk">
<div class="pan"><h3>Hero lawan <span class="mu" id="cnt">0/5</span></h3><div class="chips" id="en"></div></div>
<div class="pan"><h3>Rekomendasi pick kamu</h3><div id="rc"><p class="empty">Pilih minimal satu hero lawan.</p></div></div>
</div>
</section>
</main>
<footer><div class="wrap">Data counter dan build adalah panduan umum (daftar 133 hero per akhir November 2026). Foto hero dimuat dari metammo.com (art © Moonton) saat halaman dibuka dari komputer atau GitHub Pages (cadangan: folder images/ di repo); di pratinjau claude.ai foto diblokir, jadi pakai tombol “Impor foto hero” untuk memilih banyak file sekaligus; nama file harus sama dengan nama hero. Meta berubah tiap patch, jadi cek ulang item dan hero terbaru di dalam game.</div></footer>
<div id="m" role="dialog" aria-modal="true"><div class="box" id="bx"></div></div>
<script>
const R={Tank:"#38bdf8",Fighter:"#fb923c",Assassin:"#fb7185",Mage:"#a78bfa",Marksman:"#facc15",Support:"#34d399"};
const B={
ta:["Tough Boots","Dominance Ice","Athena’s Shield","Antique Cuirass","Immortality","Brute Force Breastplate"],
tb:["Tough Boots","Dominance Ice","Oracle","Antique Cuirass","Immortality","Athena’s Shield"],
fa:["Warrior Boots","Bloodlust Axe","War Axe","Blade of Despair","Endless Battle","Immortality"],
fb:["Warrior Boots","Bloodlust Axe","Hunter Strike","Blade of Despair","Endless Battle","Immortality"],
fc:["Warrior Boots","Bloodlust Axe","Blade of Despair","Endless Battle","Brute Force Breastplate","Immortality"],
as:["Warrior Boots","Hunter Strike","Blade of Despair","Endless Battle","Malefic Roar","Immortality"],
ma:["Arcane Boots","Lightning Truncheon","Holy Crystal","Divine Glaive","Blood Wings","Genius Wand"],
mb:["Arcane Boots","Clock of Destiny","Lightning Truncheon","Holy Crystal","Divine Glaive","Blood Wings"],
ka:["Swift Boots","Berserker’s Fury","Blade of Despair","Malefic Roar","Endless Battle","Immortality"],
kb:["Swift Boots","Scarlet Phantom","Blade of Despair","Berserker’s Fury","Wind of Nature","Immortality"],
sp:["Arcane Boots","Enchanted Talisman","Ice Queen Wand","Lightning Truncheon","Divine Glaive","Genius Wand"]};
const H=[
["Tigreal","Tank","Roam","Mudah",["Valentina","Yu Zhong","Granger"],"ta","Flicker","Kumpulkan musuh dengan skill 2, lalu ult bersama tim."],
["Khufra","Tank","Roam","Sedang",["Valentina","Granger","Brody"],"tb","Flicker","Skill 2 menahan hero yang suka dash, seperti Fanny dan Lancelot."],
["Atlas","Tank","Roam","Sedang",["Yu Zhong","Valentina","Granger"],"ta","Flicker","Tarik musuh ke arah tim, pakai ult saat tim sudah siap."],
["Franco","Tank","Roam","Sedang",["Lunox","Valentina","Yu Zhong"],"tb","Flicker","Kait musuh dari semak, jangan asal lempar saat hook belum aman."],
["Zilong","Fighter","EXP","Mudah",["Yu Zhong","Chou","Atlas"],"fa","Execute","Kuat di late game, push tower dengan pasif sebelum ikut war."],
["Paquito","Fighter","EXP","Sedang",["Yu Zhong","Atlas","Khufra"],"fb","Execute","Simpan stack Champion’s Frenzy sebelum masuk war."],
["Yu Zhong","Fighter","EXP","Sedang",["Chou","Valentina","Kagura"],"fc","Execute","Ult dipakai saat hampir mati karena memberi damage besar."],
["Chou","Fighter","EXP","Sulit",["Yu Zhong","Atlas","Khufra"],"fc","Flicker","Tarik atau tendang musuh incaran ke arah tim."],
["Alucard","Fighter","Jungle","Sedang",["Khufra","Atlas","Yu Zhong"],"fa","Retribution","Lifesteal besar di ult, hajar carry musuh lebih dulu."],
["Ruby","Fighter","EXP","Mudah",["Khufra","Atlas","Valentina"],"fb","Flicker","Tahan musuh dengan skill 2, cocok untuk pemula."],
["Lancelot","Assassin","Jungle","Sedang",["Khufra","Atlas","Tigreal"],"as","Retribution","Ult membuatnya kebal sesaat, masuk lewat sisi belakang."],
["Fanny","Assassin","Jungle","Sulit",["Eudora","Pharsa","Khufra"],"as","Retribution","Jaga energi kabel, jangan terlalu lama di tengah musuh."],
["Ling","Assassin","Jungle","Sulit",["Khufra","Eudora","Atlas"],"as","Retribution","Manfaatkan dinding untuk gerakan cepat dan kabur."],
["Gusion","Assassin","Jungle","Sulit",["Khufra","Atlas","Valentina"],"ma","Retribution","Reset skill dengan basic attack lewat dagger."],
["Hayabusa","Assassin","Jungle","Sulit",["Khufra","Atlas","Eudora"],"as","Retribution","Pakai bayangan untuk memburu satu target."],
["Eudora","Mage","Mid","Mudah",["Valentina","Fanny","Lancelot"],"ma","Flicker","Burst tinggi dari jauh, hati-hati saat diincar assassin."],
["Kagura","Mage","Mid","Sulit",["Khufra","Atlas","Fanny"],"mb","Flicker","Payung dipakai ulang untuk menyusun combo."],
["Pharsa","Mage","Mid","Sedang",["Fanny","Lancelot","Ling"],"mb","Flicker","Ult dari udara untuk menghabisi musuh dari jauh."],
["Lunox","Mage","Mid","Sedang",["Khufra","Yu Zhong","Fanny"],"ma","Flicker","Ganti mode cahaya atau gelap sesuai kebutuhan combo."],
["Valentina","Mage","Mid","Sulit",["Lancelot","Fanny","Gusion"],"mb","Flicker","Ult meniru ult musuh, pilih target paling berbahaya."],
["Layla","Marksman","Gold","Mudah",["Lancelot","Fanny","Ling"],"kb","Flicker","Sangat jauh jangkauannya, jaga jarak dari assassin."],
["Brody","Marksman","Gold","Sedang",["Fanny","Lancelot","Gusion"],"ka","Flicker","Stun dengan skill 1 lalu lanjut basic attack."],
["Beatrix","Marksman","Gold","Sulit",["Fanny","Lancelot","Hayabusa"],"kb","Flicker","Ganti senjata sesuai jarak musuh."],
["Granger","Marksman","Gold","Sulit",["Fanny","Lancelot","Gusion"],"ka","Flicker","Atur peluru dengan skill 1 dan ult dari jarak jauh."],
["Claude","Marksman","Gold","Sedang",["Fanny","Eudora","Ling"],"ka","Flicker","Aktifkan Dexter Strike saat musuh dalam jangkauan."],
["Angela","Support","Roam","Mudah",["Lancelot","Fanny","Hayabusa"],"sp","Flicker","Menempel pada carry untuk perisai dan penyembuhan."],
["Estes","Support","Roam","Mudah",["Lancelot","Fanny","Gusion"],"tb","Flicker","Jaga tim dari jauh dan jangan asal maju di awal war."]
];
const RC={T:"Tank",F:"Fighter",A:"Assassin",M:"Mage",K:"Marksman",S:"Support"};
const LN={Tank:"Roam",Fighter:"EXP",Assassin:"Jungle",Mage:"Mid",Marksman:"Gold",Support:"Roam"};
const DF=["","Mudah","Sedang","Sulit"];
const TP={Tank:"Buka war dengan crowd control dan lindungi carry.",Fighter:"Menangkan lane EXP lalu ikut war untuk membelah barisan musuh.",Assassin:"Cari carry atau mage musuh yang sendirian, masuk dari belakang.",Mage:"Jaga jarak dan pakai skill burst untuk target prioritas.",Marksman:"Farm dulu, lalu bertahan di belakang tank untuk damage stabil.",Support:"Lindungi carry dan atur rotasi serta visi tim."};
const N=`Aamon|A|3|Khufra,Atlas|ma
Akai|T|1|Valentina,Granger|ta
Aldous|F|2|Khufra,Atlas|fa
Alice|T|2|Fanny,Lancelot|ma
Alpha|F|1|Khufra,Atlas|fb
Argus|F|2|Khufra,Atlas|fb
Arlott|F|2|Khufra,Tigreal|fc
Aulus|F|2|Atlas,Yu Zhong|fa
Aurora|M|2|Fanny,Lancelot|ma
Badang|F|2|Valentina,Atlas|fb
Balmond|F|1|Khufra,Atlas|fa
Bane|F|2|Khufra,Atlas|ma
Barats|T|2|Valentina,Khufra|ta
Baxia|T|2|Granger,Brody|tb
Belerick|T|2|Valentina,Yu Zhong|ta
Benedetta|A|3|Khufra,Atlas|as
Bruno|K|1|Fanny,Lancelot|ka
Carmilla|S|2|Lancelot,Fanny|tb
Cecilion|M|2|Fanny,Lancelot|ma
Chang'e|M|1|Fanny,Lancelot|ma
Chip|S|2|Lancelot,Gusion|tb
Cici|F|1|Khufra,Atlas|fb
Clint|K|2|Fanny,Lancelot|ka
Cyclops|M|1|Fanny,Lancelot|ma
Diggie|S|1|Khufra,Atlas|sp
Dyrroth|F|2|Khufra,Atlas|fa
Edith|T|2|Valentina,Granger|ta
Esmeralda|T|2|Khufra,Fanny|tb
Faramis|S|2|Fanny,Lancelot|sp
Floryn|S|1|Lancelot,Fanny|sp
Fredrinn|F|2|Khufra,Atlas|fc
Freya|F|2|Khufra,Atlas|fb
Gatotkaca|T|1|Valentina,Granger|ta
Gloo|T|2|Khufra,Valentina|tb
Gord|M|1|Fanny,Lancelot|ma
Grock|T|1|Valentina,Granger|ta
Guinevere|F|3|Khufra,Atlas|fc
Hanabi|K|2|Fanny,Lancelot|ka
Hanzo|A|3|Khufra,Atlas|as
Harith|M|3|Fanny,Lancelot|ma
Harley|A|3|Khufra,Atlas|ma
Helcurt|A|2|Khufra,Atlas|as
Hilda|F|1|Valentina,Yu Zhong|fc
Hirara|A|2|Khufra,Atlas|as
Hylos|T|1|Valentina,Granger|ta
Irithel|K|1|Fanny,Lancelot|kb
Ixia|K|2|Fanny,Lancelot|ka
Jawhead|F|2|Khufra,Atlas|fb
Johnson|T|2|Valentina,Granger|tb
Joy|A|3|Khufra,Atlas|ma
Julian|A|3|Khufra,Atlas|as
Kadita|M|2|Fanny,Khufra|ma
Kaja|S|2|Valentina,Fanny|tb
Kalea|S|2|Valentina,Lancelot|tb
Karina|A|1|Khufra,Atlas|ma
Karrie|K|2|Fanny,Lancelot|kb
Khaleed|F|2|Khufra,Atlas|fb
Kimmy|K|2|Fanny,Lancelot|ma
Lapu-Lapu|F|2|Khufra,Atlas|fa
Leomord|F|2|Khufra,Atlas|fb
Lesley|K|2|Fanny,Lancelot|ka
Lolita|S|2|Valentina,Granger|tb
Lukas|F|2|Khufra,Atlas|fc
Luo Yi|M|3|Fanny,Lancelot|ma
Lylia|M|1|Fanny,Lancelot|mb
Marcel|S|2|Valentina,Fanny|tb
Martis|F|2|Khufra,Atlas|fb
Masha|F|1|Valentina,Yu Zhong|fc
Mathilda|S|2|Lancelot,Fanny|sp
Melissa|K|2|Fanny,Lancelot|kb
Minotaur|T|1|Valentina,Granger|tb
Minsitthar|F|2|Khufra,Atlas|fc
Miya|K|1|Fanny,Lancelot|kb
Moskov|K|2|Fanny,Lancelot|ka
Nana|M|1|Fanny,Lancelot|sp
Natalia|A|2|Khufra,Atlas|as
Natan|K|2|Fanny,Lancelot|ma
Nolan|A|2|Khufra,Atlas|as
Novaria|M|2|Fanny,Lancelot|mb
Obsidia|K|2|Fanny,Lancelot|ka
Odette|M|1|Fanny,Lancelot|ma
Phoveus|F|2|Khufra,Atlas|fb
Popol and Kupa|K|2|Fanny,Lancelot|ka
Rafaela|S|1|Fanny,Lancelot|sp
Roger|F|2|Khufra,Atlas|fb
Saber|A|1|Khufra,Atlas|as
Selena|A|3|Khufra,Atlas|ma
Silvanna|F|2|Khufra,Atlas|fc
Sora|F|2|Khufra,Atlas|fb
Sun|F|1|Khufra,Atlas|fa
Suyou|A|3|Khufra,Atlas|as
Terizla|F|1|Valentina,Yu Zhong|fc
Thamuz|F|2|Khufra,Atlas|fa
Uranus|T|1|Valentina,Granger|ta
Vale|M|2|Fanny,Lancelot|ma
Valir|M|2|Fanny,Lancelot|ma
Vexana|M|2|Fanny,Lancelot|ma
Wanwan|K|3|Fanny,Lancelot|kb
X.Borg|F|2|Khufra,Atlas|fa
Xavier|M|3|Fanny,Lancelot|ma
Yi Sun-shin|A|2|Khufra,Atlas|as
Yin|F|3|Khufra,Atlas|fb
Yve|M|3|Fanny,Lancelot|mb
Zetian|M|2|Fanny,Lancelot|ma
Zhask|M|2|Fanny,Lancelot|ma
Zhuxin|M|2|Fanny,Lancelot|ma`.split("\n");
const D=H.map(a=>({n:a[0],r:a[1],l:a[2],d:a[3],c:a[4],b:B[a[5]],s:a[6],t:a[7]})).concat(N.map(s=>{const a=s.split("|"),r=RC[a[1]];return{n:a[0],r,l:LN[r],d:DF[a[2]],c:a[3].split(","),b:B[a[4]],s:r==="Assassin"?"Retribution":r==="Fighter"?"Execute":"Flicker",t:TP[r]}})).sort((x,y)=>x.n.localeCompare(y.n));
const $=s=>document.querySelector(s);
const by=n=>D.find(h=>h.n===n);
const strong=n=>D.filter(h=>h.c.includes(n)).map(h=>h.n);
const IMG="https://metammo.com/images/mlbb/heroes/",EXT=".webp";
const hs=n=>n.toLowerCase().replace(/[^a-z0-9]+/g,"-").replace(/^-|-$/g,"");
const iu=n=>IMG+hs(n)+EXT;
const slug=n=>n.toLowerCase().replace(/[^a-z0-9]/g,"");
const PH={},GL={Tank:"🛡",Fighter:"⚔",Assassin:"🗡",Mage:"✦",Marksman:"🏹",Support:"✚"};
const hue=n=>[...n].reduce((a,c)=>a*31+c.charCodeAt(0),7)%360;
const av=h=>'<span class="av" style="--c:'+R[h.r]+';--c2:hsl('+hue(h.n)+',65%,42%)"><img src="'+(PH[slug(h.n)]||iu(h.n))+'" alt="" loading="lazy" referrerpolicy="no-referrer" data-s="'+hs(h.n)+'">'+h.n[0]+'<b class="rg">'+GL[h.r]+'</b></span>';
document.addEventListener("error",e=>{const t=e.target;if(t.tagName!=="IMG")return;if(!t.dataset.f&&t.dataset.s){t.dataset.f=1;t.src="images/"+t.dataset.s+EXT}else t.remove()},true);
const chip=n=>'<button class="chip go" data-o="'+n+'">'+n+'</button>';
let role="Semua",q="",favOnly=false,fav=new Set(),en=new Set();
try{fav=new Set(JSON.parse(localStorage.getItem("fav")||"[]"))}catch(e){}
const pop=(s,k,v)=>{const el=[...document.querySelectorAll(s)].find(x=>x.dataset[k]===v);if(el)el.classList.add("pop")};
const HV=!!document.startViewTransition&&!matchMedia("(prefers-reduced-motion:reduce)").matches;
const vt=f=>HV?document.startViewTransition(f):f();
function closeM(){const m=$("#m");m.classList.add("out");setTimeout(()=>m.classList.remove("open","out"),250)}
const save=()=>{try{localStorage.setItem("fav",JSON.stringify([...fav]))}catch(e){}};

function tabs(){$("#tabs").innerHTML=["Semua",...Object.keys(R)].map(r=>'<button class="tab'+(r===role?" on":"")+'" data-r="'+r+'">'+r+'</button>').join("")}
function grid(an){
 const l=D.filter(h=>(role==="Semua"||h.r===role)&&h.n.toLowerCase().includes(q)&&(!favOnly||fav.has(h.n)));
 $("#grid").classList.toggle("an",!!an&&!HV);
 $("#grid").innerHTML=l.length?l.map((h,i)=>'<div class="card" style="view-transition-name:c-'+slug(h.n)+';--i:'+Math.min(i,24)+';--c:'+R[h.r]+'" tabindex="0" role="button" data-o="'+h.n+'">'+av(h)+
 '<button class="star'+(fav.has(h.n)?" on":"")+'" data-f="'+h.n+'" aria-label="Favorit '+h.n+'">'+(fav.has(h.n)?"★":"☆")+'</button><h3>'+h.n+'</h3><div class="mu">'+h.r+', lane '+h.l+'</div><span class="d">'+h.d+'</span></div>').join(""):'<p class="empty">Tidak ada hero yang cocok. Ubah kata kunci atau role.</p>';
}
function modal(n){
 const h=by(n),s=strong(n);
 $("#bx").innerHTML='<div class="hh">'+av(h)+'<div><h2>'+h.n+'</h2><div class="mu">'+h.r+', lane '+h.l+', tingkat '+h.d+'</div></div><button class="x" data-x aria-label="Tutup">✕</button></div>'+
 '<p>'+h.t+'</p>'+
 '<h4>Racikan item</h4><ol class="items">'+h.b.map((x,i)=>'<li style="--i:'+i+'"><i>'+(i+1)+'</i>'+x+'</li>').join("")+'</ol>'+
 '<h4>Emblem dan spell</h4><div class="kv"><span>Emblem '+h.r+'</span><span>'+h.s+'</span></div>'+
 '<h4>Counter hero ini</h4><div class="chips cn">'+h.c.map(chip).join("")+'</div>'+
 '<h4>Kuat melawan</h4><div class="chips st">'+(s.length?s.slice(0,12).map(chip).join(""):'<span class="mu">Belum ada data.</span>')+'</div>';
 $("#m").classList.add("open");$("#m").scrollTop=0;const b=$("#bx");b.classList.remove("rise");void b.offsetWidth;b.classList.add("rise");
}
function picker(){
 $("#en").innerHTML=D.map(h=>'<button class="chip'+(en.has(h.n)?" on":"")+'" data-e="'+h.n+'">'+h.n+'</button>').join("");
 $("#cnt").textContent=en.size+"/5";
 if(!en.size){$("#rc").innerHTML='<p class="empty">Pilih minimal satu hero lawan.</p>';return}
 const r=D.filter(h=>!en.has(h.n)).map(h=>({h,v:[...en].filter(e=>by(e).c.includes(h.n))})).filter(x=>x.v.length).sort((a,b)=>b.v.length-a.v.length).slice(0,8);
 $("#rc").innerHTML=r.length?r.map(x=>'<div class="rec">'+av(x.h)+'<div><b class="f">'+x.h.n+'</b><div class="mu">Menahan '+x.v.join(", ")+'</div></div><span class="sc">'+x.v.length+'</span></div>').join(""):'<p class="empty">Belum ada counter di data untuk kombinasi ini.</p>';
}
document.addEventListener("click",e=>{
 const t=e.target.closest("[data-r],[data-f],[data-o],[data-e],[data-x]");
 if(e.target.id==="m"||(t&&t.dataset.x!==undefined)){closeM();return}
 if(!t)return;
 const d=t.dataset;
 if(d.r){role=d.r;vt(()=>{tabs();grid(1);pop("[data-r]","r",d.r)})}
 else if(d.f){fav.has(d.f)?fav.delete(d.f):fav.add(d.f);save();grid();pop("[data-f]","f",d.f)}
 else if(d.o){modal(d.o)}
 else if(d.e){if(en.has(d.e))en.delete(d.e);else if(en.size<5)en.add(d.e);picker();pop("[data-e]","e",d.e)}
});
document.addEventListener("keydown",e=>{
 if(e.key==="Escape")closeM();
 if(e.key==="Enter"&&e.target.classList.contains("card"))modal(e.target.dataset.o);
});
$("#q").addEventListener("input",e=>{q=e.target.value.trim().toLowerCase();vt(()=>grid(1))});
$("#fv").addEventListener("click",e=>{favOnly=!favOnly;e.currentTarget.classList.toggle("on",favOnly);vt(()=>grid(1))});
$("#th").addEventListener("click",()=>{
 const r=document.documentElement,dk=r.dataset.theme?r.dataset.theme==="dark":matchMedia("(prefers-color-scheme:dark)").matches;
 r.dataset.theme=dk?"light":"dark";
});
$("#pf").addEventListener("change",async e=>{
 const fs=[...e.target.files];let n=0;
 await Promise.all(fs.map(f=>new Promise(ok=>{const r=new FileReader();r.onload=()=>{PH[slug(f.name.replace(/\.[^.]+$/,""))]=r.result;n++;ok()};r.onerror=ok;r.readAsDataURL(f)})));
 $("#pn").textContent=n+" foto dimuat";grid();picker();
});
tabs();grid(1);picker();
</script>
</body>
</html>
