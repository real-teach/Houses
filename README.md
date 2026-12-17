<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Homes & Advanced Comparisons | B1–B2</title>

<style>
:root {
    --green-dark: #456b55;
    --green: #73977d;
    --green-mid: #a9c5a8;
    --green-light: #e4eee2;
    --green-pale: #f2f7ef;
    --cream: #fbfcf7;
    --text: #34463a;
    --muted: #78877b;
    --white: #ffffff;
    --correct: #dcefdc;
    --wrong: #f8e2df;
    --shadow: 0 5px 18px rgba(67, 102, 75, .09);
}

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: "Segoe UI", Arial, sans-serif;
    background: var(--green-pale);
    color: var(--text);
    line-height: 1.6;
}

header {
    background: linear-gradient(135deg, #dcebd8, #edf4e9);
    padding: 48px 20px 35px;
    text-align: center;
    border-bottom: 1px solid #d5e4d1;
}

header h1 {
    font-size: clamp(27px, 5vw, 43px);
    margin: 0;
    color: var(--green-dark);
    letter-spacing: 1px;
}

header p {
    color: #647d68;
    margin: 9px 0 0;
    font-size: 15px;
}

.subtitle {
    display: inline-block;
    margin-top: 16px;
    background: rgba(255,255,255,.7);
    padding: 6px 16px;
    border-radius: 30px;
    color: var(--green-dark);
    font-size: 12px;
    letter-spacing: 1px;
}

nav {
    position: sticky;
    top: 0;
    z-index: 20;
    background: rgba(250,252,247,.96);
    backdrop-filter: blur(10px);
    padding: 12px 10px;
    display: flex;
    gap: 8px;
    justify-content: center;
    flex-wrap: wrap;
    border-bottom: 1px solid #dce7d9;
}

nav button {
    border: 1px solid #d5e3d2;
    background: white;
    color: var(--green-dark);
    padding: 9px 14px;
    border-radius: 25px;
    cursor: pointer;
    font-size: 12px;
    font-weight: 600;
    transition: .2s;
}

nav button:hover,
nav button.active {
    background: var(--green);
    color: white;
    border-color: var(--green);
}

main {
    max-width: 1100px;
    margin: auto;
    padding: 25px 18px 60px;
}

.section {
    display: none;
    animation: fade .3s ease;
}

.section.active {
    display: block;
}

@keyframes fade {
    from {opacity:0; transform:translateY(6px);}
    to {opacity:1; transform:translateY(0);}
}

.section-heading {
    text-align: center;
    margin: 15px 0 25px;
}

.section-heading h2 {
    color: var(--green-dark);
    font-size: 28px;
    margin-bottom: 5px;
}

.section-heading p {
    color: var(--muted);
    margin: 0;
    font-size: 14px;
}

.subheading {
    color: var(--green-dark);
    font-size: 19px;
    margin: 35px 0 15px;
    padding-bottom: 8px;
    border-bottom: 2px solid #dce8d8;
}

.info-box {
    background: #e8f1e5;
    border-left: 4px solid var(--green);
    border-radius: 10px;
    padding: 14px 17px;
    margin: 18px 0;
    font-size: 14px;
}

.cards-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(175px, 1fr));
    gap: 13px;
    margin: 20px 0 35px;
}

.word-card {
    min-height: 105px;
    background: white;
    border: 1px solid #dce8d8;
    border-radius: 15px;
    padding: 18px 12px;
    cursor: pointer;
    box-shadow: var(--shadow);
    text-align: center;
    display: flex;
    flex-direction: column;
    justify-content: center;
    transition: .2s;
    user-select: none;
}

.word-card:hover {
    transform: translateY(-3px);
    border-color: var(--green-mid);
}

.word-card .english {
    font-size: 16px;
    font-weight: 700;
    color: var(--green-dark);
}

.word-card .translation {
    display: none;
    margin-top: 9px;
    padding-top: 8px;
    border-top: 1px dashed #cbdcc8;
    color: #718b72;
    font-size: 14px;
}

.word-card.flipped {
    background: #f0f6ed;
}

.word-card.flipped .translation {
    display: block;
}

.word-card .tap {
    color: #9aa99a;
    font-size: 10px;
    margin-top: 7px;
}

.exercise {
    background: white;
    border: 1px solid #dce8d8;
    border-radius: 17px;
    padding: 20px;
    margin: 18px 0;
    box-shadow: var(--shadow);
}

.exercise h3 {
    color: var(--green-dark);
    margin: 0 0 5px;
    font-size: 17px;
}

.exercise .instruction {
    color: var(--muted);
    font-size: 13px;
    margin: 0 0 18px;
}

.question {
    padding: 12px 0;
    border-bottom: 1px solid #edf1e9;
}

.question:last-child {
    border-bottom: none;
}

.question p {
    margin: 0 0 9px;
    font-weight: 600;
    font-size: 14px;
}

select, input[type="text"] {
    width: 100%;
    max-width: 520px;
    padding: 10px 12px;
    border: 1px solid #cfddca;
    border-radius: 9px;
    background: #fbfdf9;
    color: var(--text);
    font: inherit;
    font-size: 13px;
}

select:focus, input:focus {
    outline: 2px solid #b5d0b1;
    border-color: var(--green);
}

.options {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
}

.option {
    border: 1px solid #d8e5d4;
    background: #f7faf4;
    border-radius: 9px;
    padding: 8px 12px;
    cursor: pointer;
    font-size: 13px;
    transition: .15s;
}

.option:hover {
    background: #e8f1e5;
}

.option.selected {
    background: #dcebd8;
    border-color: var(--green);
}

.option.correct {
    background: var(--correct);
    border-color: #83b28a;
}

.option.incorrect {
    background: var(--wrong);
    border-color: #d69a91;
}

.action-row {
    display: flex;
    flex-wrap: wrap;
    gap: 9px;
    margin-top: 17px;
    align-items: center;
}

.check-btn, .reset-btn {
    border: none;
    border-radius: 25px;
    padding: 10px 19px;
    font-weight: 600;
    cursor: pointer;
    font-size: 13px;
}

.check-btn {
    background: var(--green);
    color: white;
}

.check-btn:hover {
    background: var(--green-dark);
}

.reset-btn {
    background: #edf2e9;
    color: var(--green-dark);
}

.result {
    font-weight: 700;
    color: var(--green-dark);
    font-size: 13px;
    margin-top: 12px;
}

.feedback {
    font-size: 12px;
    margin-top: 5px;
    color: #748676;
}

.correct-text {
    color: #4c8559;
}

.wrong-text {
    color: #b16c62;
}

.word-bank {
    background: #f0f5ed;
    border: 1px dashed #b6cbb1;
    border-radius: 10px;
    padding: 12px;
    margin: 12px 0 16px;
    font-size: 13px;
    line-height: 2;
}

.theory-card {
    background: white;
    border: 1px solid #dce8d8;
    border-radius: 16px;
    padding: 19px;
    margin: 15px 0;
    box-shadow: var(--shadow);
}

.theory-card h3 {
    color: var(--green-dark);
    margin: 0 0 9px;
    font-size: 17px;
}

.formula {
    background: #eff5eb;
    border-radius: 9px;
    padding: 11px 14px;
    color: #47694e;
    font-weight: 700;
    margin: 10px 0;
    font-size: 14px;
}

.example {
    padding: 7px 0;
    border-bottom: 1px solid #edf1e9;
    font-size: 14px;
}

.example:last-child {
    border-bottom: none;
}

.example b {
    color: var(--green-dark);
}

.translation-note {
    display: block;
    font-size: 12px;
    color: #829083;
    margin-top: 2px;
}

footer {
    background: #e3eddf;
    color: #617765;
    text-align: center;
    padding: 25px 15px;
    font-size: 12px;
    line-height: 1.9;
}

.progress-bar {
    height: 7px;
    background: #e6eee2;
    border-radius: 10px;
    overflow: hidden;
    margin: 10px 0 20px;
}

.progress-fill {
    height: 100%;
    width: 0;
    background: var(--green);
    transition: .3s;
}

@media(max-width:600px) {
    header {padding: 35px 15px 25px;}
    nav {gap: 5px;}
    nav button {padding: 8px 10px; font-size: 11px;}
    main {padding: 18px 12px 40px;}
    .exercise {padding: 15px;}
    .cards-grid {grid-template-columns: repeat(2, 1fr); gap: 9px;}
    .word-card {min-height: 95px; padding: 12px 7px;}
    .word-card .english {font-size: 14px;}
}
</style>
</head>

<body>

<header>
    <h1>HOME SWEET HOME</h1>
    <p>Types of homes • Parts of a house • Describing places • Advanced comparisons</p>
    <span class="subtitle">ENGLISH VOCABULARY & GRAMMAR · B1–B2</span>
</header>

<nav>
    <button class="active" onclick="showSection('types',this)">🏡 Types of home</button>
    <button onclick="showSection('parts',this)">🌿 Parts of a house</button>
    <button onclick="showSection('describing',this)">🪴 Describing homes</button>
    <button onclick="showSection('comparisons',this)">📈 Comparisons</button>
</nav>

<main>

<!-- ================================================== -->
<!-- SECTION 1: TYPES OF HOME -->
<!-- ================================================== -->

<section id="types" class="section active">

<div class="section-heading">
    <h2>🏡 Types of home</h2>
    <p>Learn the vocabulary. Click on a card to reveal its Russian translation.</p>
</div>

<div class="info-box">
    <b>Study tip:</b> First try to remember the meaning without turning the card over.
    Then click to check yourself.
</div>

<div class="cards-grid" id="cards-types"></div>

<h2 class="subheading">Practice 1 — Choose the correct meaning</h2>
<div class="exercise" id="types-mc"></div>

<h2 class="subheading">Practice 2 — Match the definitions</h2>
<div class="exercise" id="types-match"></div>

<h2 class="subheading">Practice 3 — Complete the sentences</h2>
<div class="exercise" id="types-gap"></div>

</section>


<!-- ================================================== -->
<!-- SECTION 2: PARTS OF A HOUSE -->
<!-- ================================================== -->

<section id="parts" class="section">

<div class="section-heading">
    <h2>🌿 Parts of a house and garden</h2>
    <p>Explore the different parts of a home and its outdoor space.</p>
</div>

<div class="cards-grid" id="cards-parts"></div>

<h2 class="subheading">Practice 1 — Choose the correct meaning</h2>
<div class="exercise" id="parts-mc"></div>

<h2 class="subheading">Practice 2 — Match the definitions</h2>
<div class="exercise" id="parts-match"></div>

<h2 class="subheading">Practice 3 — Complete the sentences</h2>
<div class="exercise" id="parts-gap"></div>

</section>


<!-- ================================================== -->
<!-- SECTION 3: DESCRIBING HOMES -->
<!-- ================================================== -->

<section id="describing" class="section">

<div class="section-heading">
    <h2>🪴 Describing houses and rooms</h2>
    <p>Adjectives and expressions for describing homes, rooms and locations.</p>
</div>

<div class="cards-grid" id="cards-describing"></div>

<h2 class="subheading">Practice 1 — Choose the correct meaning</h2>
<div class="exercise" id="describing-mc"></div>

<h2 class="subheading">Practice 2 — Match the definitions</h2>
<div class="exercise" id="describing-match"></div>

<h2 class="subheading">Practice 3 — Complete the sentences</h2>
<div class="exercise" id="describing-gap"></div>

</section>


<!-- ================================================== -->
<!-- SECTION 4: ADVANCED COMPARISONS -->
<!-- ================================================== -->

<section id="comparisons" class="section">

<div class="section-heading">
    <h2>📈 Advanced comparisons</h2>
    <p>Complex comparative structures · B1–B2</p>
</div>

<div class="info-box">
    In this section, you will practise comparisons that help you describe houses,
    rooms, prices, locations and changes over time.
</div>

<h2 class="subheading">1. Double comparatives</h2>

<div class="theory-card">
    <h3>Changes that become stronger</h3>
    <div class="formula">comparative + and + comparative</div>

    We use this structure to describe something that is gradually changing.

    <div class="example">
        The weather is getting <b>colder and colder</b>.
        <span class="translation-note">Погода становится всё холоднее и холоднее.</span>
    </div>
    <div class="example">
        Houses in this area are becoming <b>more and more expensive</b>.
        <span class="translation-note">Дома в этом районе становятся всё дороже и дороже.</span>
    </div>
    <div class="example">
        The room seemed <b>smaller and smaller</b> as more people arrived.
        <span class="translation-note">Комната казалась всё меньше и меньше по мере того, как приходили люди.</span>
    </div>
    <div class="example">
        It is getting <b>harder and harder</b> to find an affordable flat.
        <span class="translation-note">Находить доступную квартиру становится всё труднее.</span>
    </div>
    <div class="example">
        The neighbourhood is becoming <b>less and less popular</b>.
        <span class="translation-note">Район становится всё менее популярным.</span>
    </div>
</div>


<h2 class="subheading">2. The ... the ... comparisons</h2>

<div class="theory-card">
    <h3>One change causes another</h3>
    <div class="formula">The + comparative ..., the + comparative ...</div>

    Эта конструкция показывает зависимость двух изменений: чем ..., тем ...

    <div class="example">
        <b>The more we spend on rent, the less we'll have for other things.</b>
        <span class="translation-note">Чем больше мы тратим на аренду, тем меньше у нас остаётся на другие вещи.</span>
    </div>
    <div class="example">
        <b>The longer I work, the more I see.</b>
        <span class="translation-note">Чем дольше я работаю, тем больше вижу.</span>
    </div>
    <div class="example">
        <b>The bigger the house, the more expensive it is to maintain.</b>
        <span class="translation-note">Чем больше дом, тем дороже его содержать.</span>
    </div>
    <div class="example">
        <b>The closer you live to the city centre, the higher the rent.</b>
        <span class="translation-note">Чем ближе ты живёшь к центру, тем выше аренда.</span>
    </div>
    <div class="example">
        <b>The less space we have, the more carefully we need to organise it.</b>
        <span class="translation-note">Чем меньше у нас пространства, тем тщательнее нужно его организовать.</span>
    </div>
    <div class="example">
        <b>The earlier we book, the more choice we'll have.</b>
        <span class="translation-note">Чем раньше мы забронируем, тем больший выбор у нас будет.</span>
    </div>
    <div class="example">
        <b>The more you look around, the better deal you may find.</b>
        <span class="translation-note">Чем больше ты ищешь, тем более выгодный вариант можешь найти.</span>
    </div>
    <div class="example">
        <b>The further away the house is, the quieter the area tends to be.</b>
        <span class="translation-note">Чем дальше находится дом, тем обычно тише район.</span>
    </div>
</div>


<h2 class="subheading">3. Comparisons with than I thought / expected / imagined</h2>

<div class="theory-card">
    <h3>Comparing reality with expectations</h3>
    <div class="formula">comparative + than + subject + expected / thought / imagined</div>

    <div class="example">
        The flat is <b>smaller than I expected</b>.
        <span class="translation-note">Квартира меньше, чем я ожидал(а).</span>
    </div>
    <div class="example">
        The journey was <b>longer than we thought</b>.
        <span class="translation-note">Поездка оказалась дольше, чем мы думали.</span>
    </div>
    <div class="example">
        The house was <b>more expensive than I had imagined</b>.
        <span class="translation-note">Дом оказался дороже, чем я себе представлял(а).</span>
    </div>
    <div class="example">
        The garden is <b>much bigger than it looks</b>.
        <span class="translation-note">Сад намного больше, чем кажется.</span>
    </div>
    <div class="example">
        The area is <b>far quieter than I remember</b>.
        <span class="translation-note">Район гораздо тише, чем я помню.</span>
    </div>
    <div class="example">
        The renovation took <b>longer than we had planned</b>.
        <span class="translation-note">Ремонт занял больше времени, чем мы планировали.</span>
    </div>
</div>


<h2 class="subheading">4. The least / the fewest / the most / the best</h2>

<div class="theory-card">
    <h3>Superlative comparisons</h3>

    <div class="formula">the least + adjective = наименее ...</div>
    <div class="example">
        This is <b>the least expensive</b> house in the area.
        <span class="translation-note">Это самый недорогой дом в районе.</span>
    </div>
    <div class="example">
        It is <b>the least convenient</b> option.
        <span class="translation-note">Это наименее удобный вариант.</span>
    </div>

    <div class="formula">the fewest + plural countable noun = наименьшее количество</div>
    <div class="example">
        This flat has <b>the fewest rooms</b>.
        <span class="translation-note">В этой квартире меньше всего комнат.</span>
    </div>
    <div class="example">
        The cottage has <b>the fewest windows</b>.
        <span class="translation-note">В этом коттедже меньше всего окон.</span>
    </div>

    <div class="formula">the least + uncountable noun = наименьшее количество</div>
    <div class="example">
        This studio offers <b>the least space</b>.
        <span class="translation-note">Эта студия предлагает меньше всего пространства.</span>
    </div>
    <div class="example">
        We have <b>the least amount of storage space</b>.
        <span class="translation-note">У нас наименьшее количество места для хранения.</span>
    </div>

    <div class="formula">the best / the worst / the most impressive</div>
    <div class="example">
        This is <b>the best house we've seen</b>.
        <span class="translation-note">Это лучший дом из всех, что мы видели.</span>
    </div>
    <div class="example">
        It was <b>the most impressive property</b> on the market.
        <span class="translation-note">Это была самая впечатляющая недвижимость на рынке.</span>
    </div>
</div>


<h2 class="subheading">5. Other useful comparison structures</h2>

<div class="theory-card">
    <h3>More ways to compare</h3>

    <div class="formula">as + adjective + as</div>
    <div class="example">
        The kitchen is <b>as spacious as</b> the living room.
        <span class="translation-note">Кухня такая же просторная, как гостиная.</span>
    </div>

    <div class="formula">not as / so + adjective + as</div>
    <div class="example">
        The garden isn't <b>as large as</b> we wanted.
        <span class="translation-note">Сад не такой большой, как мы хотели.</span>
    </div>

    <div class="formula">nowhere near as + adjective + as</div>
    <div class="example">
        The flat is <b>nowhere near as expensive as</b> the villa.
        <span class="translation-note">Квартира и близко не такая дорогая, как вилла.</span>
    </div>

    <div class="formula">much / far / a lot / slightly + comparative</div>
    <div class="example">
        This area is <b>much quieter</b> than the city centre.
        <span class="translation-note">Этот район намного тише центра города.</span>
    </div>
    <div class="example">
        The second house is <b>slightly bigger</b>.
        <span class="translation-note">Второй дом немного больше.</span>
    </div>

    <div class="formula">by far + the superlative</div>
    <div class="example">
        This is <b>by far the most beautiful</b> house we've visited.
        <span class="translation-note">Это безусловно самый красивый дом из всех, которые мы посетили.</span>
    </div>

    <div class="formula">twice / three times as + adjective + as</div>
    <div class="example">
        The new flat is <b>twice as large as</b> our old one.
        <span class="translation-note">Новая квартира в два раза больше старой.</span>
    </div>

    <div class="formula">not nearly as + adjective + as</div>
    <div class="example">
        The house is <b>not nearly as modern as</b> the advertisement suggested.
        <span class="translation-note">Дом далеко не такой современный, как говорилось в объявлении.</span>
    </div>

    <div class="formula">the sooner ..., the better</div>
    <div class="example">
        <b>The sooner we find a flat, the better.</b>
        <span class="translation-note">Чем скорее мы найдём квартиру, тем лучше.</span>
    </div>
</div>


<!-- COMPARISON EXERCISES -->

<h2 class="subheading">Practice 1 — Choose the correct structure</h2>
<div class="exercise" id="comp-mc"></div>

<h2 class="subheading">Practice 2 — Complete the comparisons</h2>
<div class="exercise" id="comp-gap"></div>

<h2 class="subheading">Practice 3 — Complete the second sentence</h2>
<div class="exercise" id="comp-transform"></div>

</section>

</main>

<footer>
    <b>Created by @moonlyc ✦</b><br>
    Instagram: @moonlyc<br>
    Telegram: @moonlyc
</footer>


<script>
/* =====================================================
   VOCABULARY
===================================================== */

const vocabulary = {

types: [
["bungalow","одноэтажный дом (обычно без лестницы)"],
["detached house","отдельно стоящий дом"],
["farmhouse","фермерский дом"],
["flat","квартира"],
["houseboat","дом на воде, плавучий дом"],
["mansion","особняк"],
["mobile home","мобильный дом"],
["semi-detached house","дом, соединённый с соседним одной общей стеной"],
["terraced house","дом в ряду соединённых домов"],
["thatched cottage","коттедж с соломенной крышей"],
["villa","вилла"]
],

parts: [
["attic","чердак, мансарда"],
["balcony","балкон"],
["basement","подвальное помещение, цокольный этаж"],
["cellar","погреб, подвал"],
["conservatory","застеклённая веранда, зимний сад"],
["drive","подъездная дорожка к дому"],
["extension","пристройка"],
["fence","забор"],
["flower bed","цветочная клумба"],
["garage","гараж"],
["gate","ворота, калитка"],
["hall","прихожая, холл"],
["hedge","живая изгородь"],
["landing","площадка между лестничными пролётами"],
["lawn","газон"],
["path","дорожка"],
["patio","внутренний дворик, мощёная площадка"],
["pond","пруд"],
["porch","крыльцо, веранда у входа"],
["shutters","ставни"],
["sliding doors","раздвижные двери"],
["stairs","лестница"],
["swimming pool","бассейн"]
],

describing: [
["beautifully restored","прекрасно отреставрированный"],
["charming","очаровательный"],
["contemporary","современный"],
["conveniently located","удобно расположенный"],
["cosy","уютный"],
["cramped","тесный, стеснённый"],
["dilapidated","обветшалый, полуразрушенный"],
["impressive","впечатляющий"],
["peaceful","спокойный, тихий"],
["popular area","популярный район"],
["lively area","оживлённый район"],
["remote","удалённый, отдалённый"],
["spacious","просторный"],
["substantial","большой, значительный, внушительный"],
["tiny","крошечный"]
]

};


/* =====================================================
   NAVIGATION
===================================================== */

function showSection(id, btn) {
    document.querySelectorAll(".section").forEach(s => s.classList.remove("active"));
    document.getElementById(id).classList.add("active");

    document.querySelectorAll("nav button").forEach(b => b.classList.remove("active"));
    btn.classList.add("active");

    window.scrollTo({top:0, behavior:"smooth"});
}


/* =====================================================
   HELPERS
===================================================== */

function shuffle(array) {
    const a = [...array];
    for (let i = a.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [a[i],a[j]] = [a[j],a[i]];
    }
    return a;
}

function escapeHTML(str) {
    return String(str).replace(/[&<>"']/g, m => ({
        "&":"&amp;",
        "<":"&lt;",
        ">":"&gt;",
        '"':"&quot;",
        "'":"&#039;"
    })[m]);
}

function renderCards(key) {
    const container = document.getElementById("cards-" + key);

    container.innerHTML = vocabulary[key].map(([word,translation]) => `
        <div class="word-card" onclick="this.classList.toggle('flipped')">
            <div class="english">${escapeHTML(word)}</div>
            <div class="translation">${escapeHTML(translation)}</div>
            <div class="tap">CLICK TO REVEAL</div>
        </div>
    `).join("");
}

function normalize(value) {
    return value.trim().toLowerCase().replace(/[.,!?;:]/g,"").replace(/\s+/g," ");
}

function makeResult(container, correct, total) {
    const old = container.querySelector(".result");
    if (old) old.remove();

    const p = document.createElement("div");
    p.className = "result";
    p.textContent = `Your result: ${correct} / ${total}`;
    container.appendChild(p);
}


/* =====================================================
   GENERIC VOCABULARY EXERCISES
===================================================== */

const gapSentences = {

types: [
["We live in a small house with no upstairs. It is a ________.","bungalow"],
["A ________ is a house that stands on its own, not joined to another house.","detached house"],
["My grandparents live on a farm in an old ________.","farmhouse"],
["We rented a ________ in the city centre on the fifth floor.","flat"],
["They live on a ________ and can travel along the river.","houseboat"],
["The celebrity owns a huge ________ with twenty bedrooms.","mansion"],
["A ________ can be moved from one location to another.","mobile home"],
["A ________ shares one wall with another house.","semi-detached house"],
["Many families live in a ________ in this street; the houses are joined in a row.","terraced house"],
["The old ________ has a beautiful straw roof.","thatched cottage"],
["They bought a holiday ________ near the sea.","villa"]
],

parts: [
["We store old boxes in the ________ under the roof.","attic"],
["She enjoys having breakfast on the ________.","balcony"],
["The car is parked in the ________ below the house.","basement"],
["They keep old wine in the cool ________.","cellar"],
["The plants grow well in the glass ________.","conservatory"],
["You can park your car on the ________ in front of the house.","drive"],
["They built an ________ to create a larger kitchen.","extension"],
["The dog cannot get out because there is a ________ around the garden.","fence"],
["Tulips and roses are growing in the ________.","flower bed"],
["We keep the car and bicycles in the ________.","garage"],
["Please close the ________ when you leave.","gate"],
["Leave your shoes in the ________ near the front door.","hall"],
["A tall ________ separates our garden from the neighbour's.","hedge"],
["We stopped on the ________ to look at the family photographs.","landing"],
["The children are playing football on the ________.","lawn"],
["A stone ________ leads from the gate to the front door.","path"],
["We had lunch outside on the ________.","patio"],
["There are goldfish swimming in the ________.","pond"],
["We sat on the ________ and waited for the door to open.","porch"],
["The windows have wooden ________ to keep the sunlight out.","shutters"],
["The kitchen has large ________ that open onto the garden.","sliding doors"],
["Be careful when you walk down the ________.","stairs"],
["The hotel has a large outdoor ________.","swimming pool"]
],

describing: [
["The old building was ________ and looks almost new now.","beautifully restored"],
["It is a ________ little cottage with flowers around the door.","charming"],
["The apartment has a ________ design with clean lines and large windows.","contemporary"],
["The hotel is ________, close to the station and shops.","conveniently located"],
["The living room is warm and ________ in winter.","cosy"],
["There are too many things in this small room. It feels ________.","cramped"],
["The roof is damaged and the building looks ________.","dilapidated"],
["The view from the balcony is really ________.","impressive"],
["We moved to a ________ village away from traffic and noise.","peaceful"],
["The cafés and shops make it a ________ among young people.","popular area"],
["The city centre is a ________ with lots of restaurants and nightlife.","lively area"],
["The cottage is in a ________ part of the countryside, far from the nearest town.","remote"],
["The kitchen is large and ________, with plenty of room to cook.","spacious"],
["They own a ________ property with a large garden and several buildings.","substantial"],
["The bathroom is absolutely ________; there is barely enough room to move.","tiny"]
]

};


/* =====================================================
   MULTIPLE CHOICE
===================================================== */

function buildMC(key) {
    const data = vocabulary[key];
    const questions = shuffle(data).slice(0, Math.min(8,data.length));
    const box = document.getElementById(key + "-mc");

    box.innerHTML = `
        <h3>Choose the correct translation</h3>
        <p class="instruction">Выбери правильный перевод английского слова.</p>
        <div class="mc-content"></div>
        <div class="action-row">
            <button class="check-btn">Check answers</button>
            <button class="reset-btn">Try again</button>
        </div>
    `;

    const content = box.querySelector(".mc-content");

    questions.forEach((item,i) => {
        const distractors = shuffle(data.filter(x=>x!==item)).slice(0,3).map(x=>x[1]);
        const options = shuffle([item[1],...distractors]);

        const q = document.createElement("div");
        q.className = "question";
        q.innerHTML = `
            <p>${i+1}. ${escapeHTML(item[0])}</p>
            <div class="options">
                ${options.map(o=>`
                    <button class="option" data-answer="${escapeHTML(o)}">${escapeHTML(o)}</button>
                `).join("")}
            </div>
            <div class="feedback"></div>
        `;

        q.dataset.correct = item[1];

        q.querySelectorAll(".option").forEach(btn=>{
            btn.onclick = ()=>{
                q.querySelectorAll(".option").forEach(b=>b.classList.remove("selected"));
                btn.classList.add("selected");
            };
        });

        content.appendChild(q);
    });

    box.querySelector(".check-btn").onclick = ()=>{
        let score=0;
        const qs = content.querySelectorAll(".question");

        qs.forEach(q=>{
            const selected=q.querySelector(".selected");
            const feedback=q.querySelector(".feedback");

            q.querySelectorAll(".option").forEach(b=>{
                b.classList.remove("correct","incorrect");
                if(b.dataset.answer===q.dataset.correct) b.classList.add("correct");
            });

            if(selected && selected.dataset.answer===q.dataset.correct) {
                score++;
                feedback.textContent="Correct!";
                feedback.className="feedback correct-text";
            } else {
                feedback.textContent="Correct answer: "+q.dataset.correct;
                feedback.className="feedback wrong-text";
            }
        });

        makeResult(box,score,qs.length);
    };

    box.querySelector(".reset-btn").onclick=()=>buildMC(key);
}


/* =====================================================
   MATCHING
===================================================== */

function buildMatch(key) {
    const data = vocabulary[key];
    const subset = shuffle(data).slice(0,Math.min(8,data.length));
    const definitions = shuffle(subset);

    const box=document.getElementById(key+"-match");

    box.innerHTML=`
        <h3>Match the words and definitions</h3>
        <p class="instruction">Подбери к каждому английскому слову правильный русский перевод.</p>
        <div class="match-content"></div>
        <div class="action-row">
            <button class="check-btn">Check answers</button>
            <button class="reset-btn">Try again</button>
        </div>
    `;

    const content=box.querySelector(".match-content");

    subset.forEach(([word,translation],i)=>{
        const q=document.createElement("div");
        q.className="question";
        q.innerHTML=`
            <p>${i+1}. ${escapeHTML(word)}</p>
            <select>
                <option value="">Choose a translation...</option>
                ${definitions.map(d=>`
                    <option value="${escapeHTML(d[1])}">${escapeHTML(d[1])}</option>
                `).join("")}
            </select>
            <div class="feedback"></div>
        `;
        q.dataset.correct=translation;
        content.appendChild(q);
    });

    box.querySelector(".check-btn").onclick=()=>{
        let score=0;
        const qs=content.querySelectorAll(".question");

        qs.forEach(q=>{
            const value=q.querySelector("select").value;
            const fb=q.querySelector(".feedback");

            if(value===q.dataset.correct){
                score++;
                fb.textContent="Correct!";
                fb.className="feedback correct-text";
            } else {
                fb.textContent="Correct answer: "+q.dataset.correct;
                fb.className="feedback wrong-text";
            }
        });

        makeResult(box,score,qs.length);
    };

    box.querySelector(".reset-btn").onclick=()=>buildMatch(key);
}


/* =====================================================
   GAP FILLING
===================================================== */

function buildGap(key) {
    const data=shuffle(gapSentences[key]).slice(0,8);
    const box=document.getElementById(key+"-gap");

    const wordBank=shuffle(data.map(x=>x[1]));

    box.innerHTML=`
        <h3>Complete the sentences</h3>
        <p class="instruction">Вставь подходящее слово или выражение. Используй каждое выражение один раз.</p>
        <div class="word-bank"><b>Word bank:</b><br>${wordBank.map(escapeHTML).join(" · ")}</div>
        <div class="gap-content"></div>
        <div class="action-row">
            <button class="check-btn">Check answers</button>
            <button class="reset-btn">Try again</button>
        </div>
    `;

    const content=box.querySelector(".gap-content");

    data.forEach((item,i)=>{
        const q=document.createElement("div");
        q.className="question";

        const parts=item[0].split("________");

        q.innerHTML=`
            <p>${i+1}. ${escapeHTML(parts[0])}
            <input type="text" autocomplete="off" placeholder="Your answer">
            ${escapeHTML(parts[1]||"")}</p>
            <div class="feedback"></div>
        `;

        q.dataset.correct=item[1];
        content.appendChild(q);
    });

    box.querySelector(".check-btn").onclick=()=>{
        let score=0;
        const qs=content.querySelectorAll(".question");

        qs.forEach(q=>{
            const input=q.querySelector("input");
            const fb=q.querySelector(".feedback");

            if(normalize(input.value)===normalize(q.dataset.correct)){
                score++;
                fb.textContent="Correct!";
                fb.className="feedback correct-text";
            } else {
                fb.textContent="Correct answer: "+q.dataset.correct;
                fb.className="feedback wrong-text";
            }
        });

        makeResult(box,score,qs.length);
    };

    box.querySelector(".reset-btn").onclick=()=>buildGap(key);
}


/* =====================================================
   COMPARISON EXERCISE 1
===================================================== */

const compMC = [
["The rent is getting ________ and ________ every year.","higher / higher",["high / high","highest / highest","more high / more high"]],
["This is ________ house we've seen so far.","the best",["better","the better","best"]],
["The second flat is ________ than I expected.","much smaller",["more smaller","the most small","smallest"]],
["The ________ we spend on rent, the less we can save.","more",["most","much","many"]],
["This is ________ expensive option on the list.","the least",["the fewer","less","the fewest"]],
["The cottage has ________ rooms of all the properties.","the fewest",["the least","less","few"]],
["The new house is twice ________ as our old one.","as large",["larger","large","the largest"]],
["The sooner we decide, ________.","the better",["better","the best","the more good"]],
["The area is becoming ________ popular.","less and less",["least and least","little and little","the less"]],
["The longer I live here, ________ I like the neighbourhood.","the more",["more","the most","the much"]]
];

function buildCompMC(){
    const box=document.getElementById("comp-mc");
    const questions=shuffle(compMC).slice(0,8);

    box.innerHTML=`
        <h3>Choose the correct option</h3>
        <p class="instruction">Выбери грамматически правильный вариант.</p>
        <div class="mc-content"></div>
        <div class="action-row">
            <button class="check-btn">Check answers</button>
            <button class="reset-btn">Try again</button>
        </div>
    `;

    const content=box.querySelector(".mc-content");

    questions.forEach((item,i)=>{
        const options=shuffle([item[1],...item[2]]);
        const q=document.createElement("div");
        q.className="question";
        q.dataset.correct=item[1];

        q.innerHTML=`
            <p>${i+1}. ${escapeHTML(item[0])}</p>
            <div class="options">
                ${options.map(o=>`<button class="option" data-answer="${escapeHTML(o)}">${escapeHTML(o)}</button>`).join("")}
            </div>
            <div class="feedback"></div>
        `;

        q.querySelectorAll(".option").forEach(btn=>{
            btn.onclick=()=>{
                q.querySelectorAll(".option").forEach(b=>b.classList.remove("selected"));
                btn.classList.add("selected");
            };
        });

        content.appendChild(q);
    });

    box.querySelector(".check-btn").onclick=()=>{
        let score=0;
        const qs=content.querySelectorAll(".question");

        qs.forEach(q=>{
            const selected=q.querySelector(".selected");
            const fb=q.querySelector(".feedback");

            q.querySelectorAll(".option").forEach(b=>{
                if(b.dataset.answer===q.dataset.correct)b.classList.add("correct");
            });

            if(selected && selected.dataset.answer===q.dataset.correct){
                score++;
                fb.textContent="Correct!";
                fb.className="feedback correct-text";
            } else {
                fb.textContent="Correct answer: "+q.dataset.correct;
                fb.className="feedback wrong-text";
            }
        });

        makeResult(box,score,qs.length);
    };

    box.querySelector(".reset-btn").onclick=buildCompMC;
}


/* =====================================================
   COMPARISON EXERCISE 2
===================================================== */

const compGap = [
["The weather is getting ________ and ________. (cold)","colder and colder"],
["The more we spend on rent, the ________ we'll have for other things. (little)","less"],
["The house was more expensive than I had ________. (imagine)","imagined"],
["This is the ________ expensive property in the area. (least)","least"],
["The ________ we look, the better deal we may find. (much)","more"],
["The journey was ________ than we expected. (long)","longer"],
["The new flat is twice as ________ as the old one. (large)","large"],
["The ________ the house, the more expensive it is to maintain. (big)","bigger"],
["The area is becoming more and more ________. (popular)","popular"],
["This is by far the ________ impressive house we've visited. (much)","most"],
["The flat isn't as ________ as the photos suggested. (spacious)","spacious"],
["The sooner we move, the ________. (good)","better"]
];

function buildCompGap(){
    const box=document.getElementById("comp-gap");
    const questions=shuffle(compGap).slice(0,9);

    box.innerHTML=`
        <h3>Complete the comparisons</h3>
        <p class="instruction">Впиши правильную форму слова или необходимую часть конструкции.</p>
        <div class="gap-content"></div>
        <div class="action-row">
            <button class="check-btn">Check answers</button>
            <button class="reset-btn">Try again</button>
        </div>
    `;

    const content=box.querySelector(".gap-content");

    questions.forEach((item,i)=>{
        const q=document.createElement("div");
        q.className="question";
        q.dataset.correct=item[1];
        q.innerHTML=`
            <p>${i+1}. ${escapeHTML(item[0])}</p>
            <input type="text" placeholder="Your answer" autocomplete="off">
            <div class="feedback"></div>
        `;
        content.appendChild(q);
    });

    box.querySelector(".check-btn").onclick=()=>{
        let score=0;
        const qs=content.querySelectorAll(".question");

        qs.forEach(q=>{
            const value=normalize(q.querySelector("input").value);
            const fb=q.querySelector(".feedback");

            if(value===normalize(q.dataset.correct)){
                score++;
                fb.textContent="Correct!";
                fb.className="feedback correct-text";
            } else {
                fb.textContent="Correct answer: "+q.dataset.correct;
                fb.className="feedback wrong-text";
            }
        });

        makeResult(box,score,qs.length);
    };

    box.querySelector(".reset-btn").onclick=buildCompGap;
}


/* =====================================================
   COMPARISON EXERCISE 3
===================================================== */

const compTransform = [
{
    prompt:"The rent is high. The flat is small.",
    instruction:"Use: The higher ..., the less ...",
    answer:"The higher the rent, the less space we have."
},
{
    prompt:"I expected the house to be cheap, but it was more expensive.",
    instruction:"Use: more expensive than ...",
    answer:"The house was more expensive than I expected."
},
{
    prompt:"The weather is becoming cold.",
    instruction:"Use a double comparative.",
    answer:"The weather is getting colder and colder."
},
{
    prompt:"No other house we've seen is as good as this one.",
    instruction:"Use: the best ...",
    answer:"This is the best house we've seen."
},
{
    prompt:"We have little space. We need to organise it carefully.",
    instruction:"Use: The less ..., the more ...",
    answer:"The less space we have, the more carefully we need to organise it."
},
{
    prompt:"The new flat is very much bigger than the old one. It is two times bigger.",
    instruction:"Use: twice as ... as",
    answer:"The new flat is twice as large as the old one."
},
{
    prompt:"It is difficult to find a cheap flat. It is becoming more difficult.",
    instruction:"Use: harder and harder",
    answer:"It is getting harder and harder to find a cheap flat."
},
{
    prompt:"We should book early. Then we will have more choice.",
    instruction:"Use: The earlier ..., the more ...",
    answer:"The earlier we book, the more choice we'll have."
},
{
    prompt:"The house is not nearly as modern as the advertisement suggested.",
    instruction:"Rewrite using: less ... than",
    answer:"The house is less modern than the advertisement suggested."
}
];

function buildCompTransform(){
    const box=document.getElementById("comp-transform");
    const questions=shuffle(compTransform).slice(0,7);

    box.innerHTML=`
        <h3>Rewrite the sentences</h3>
        <p class="instruction">Перепиши предложения, используя указанную конструкцию. Сохрани исходный смысл.</p>
        <div class="transform-content"></div>
        <div class="action-row">
            <button class="check-btn">Show sample answers</button>
            <button class="reset-btn">Try again</button>
        </div>
    `;

    const content=box.querySelector(".transform-content");

    questions.forEach((item,i)=>{
        const q=document.createElement("div");
        q.className="question";
        q.innerHTML=`
            <p>${i+1}. ${escapeHTML(item.prompt)}</p>
            <div class="feedback">${escapeHTML(item.instruction)}</div>
            <input type="text" placeholder="Write the new sentence...">
            <div class="sample" style="display:none;color:#4c8559;font-size:13px;margin-top:8px;"></div>
        `;
        q.dataset.answer=item.answer;
        content.appendChild(q);
    });

    box.querySelector(".check-btn").onclick=()=>{
        content.querySelectorAll(".question").forEach(q=>{
            const sample=q.querySelector(".sample");
            sample.style.display="block";
            sample.textContent="Sample answer: "+q.dataset.answer;
        });
    };

    box.querySelector(".reset-btn").onclick=buildCompTransform;
}


/* =====================================================
   INITIALISE EVERYTHING
===================================================== */

["types","parts","describing"].forEach(key=>{
    renderCards(key);
    buildMC(key);
    buildMatch(key);
    buildGap(key);
});

buildCompMC();
buildCompGap();
buildCompTransform();

</script>

</body>
</html>
