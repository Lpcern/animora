<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Animora Premium</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background: #100d19;
    color: white;
    font-family: Arial, sans-serif;
}

header {
    padding: 22px;
    background: #191326;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    color: #bd91ff;
    font-size: 25px;
    font-weight: bold;
}

header a {
    color: white;
    text-decoration: none;
}

.hero {
    text-align: center;
    padding: 75px 20px 45px;
    background: linear-gradient(135deg, #372052, #100d19);
}

.hero h1 {
    font-size: 38px;
    color: #d5b5ff;
    margin-bottom: 18px;
}

.hero p {
    color: #d0c5df;
    line-height: 1.7;
}

.container {
    max-width: 1000px;
    margin: auto;
    padding: 35px 20px;
}

h2 {
    text-align: center;
    margin-bottom: 30px;
}

.plans {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 22px;
}

.card {
    background: #201a2e;
    border: 1px solid #443458;
    border-radius: 18px;
    padding: 30px 22px;
}

.premium {
    border: 2px solid #a879ff;
    background: linear-gradient(160deg, #302044, #201a2e);
}

.card h3 {
    font-size: 23px;
    margin-bottom: 15px;
}

.price {
    font-size: 30px;
    color: #c49aff;
    margin: 20px 0;
    font-weight: bold;
}

.card ul {
    list-style: none;
    line-height: 2.5;
    color: #d5cce0;
}

button {
    width: 100%;
    padding: 14px;
    border: none;
    border-radius: 10px;
    background: #9661e8;
    color: white;
    font-size: 16px;
    font-weight: bold;
    margin-top: 25px;
    cursor: pointer;
}

button:hover {
    background: #ad80f5;
}

.features {
    margin-top: 65px;
}

.feature-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 15px;
}

.feature {
    padding: 23px;
    background: #201a2e;
    border-radius: 13px;
    text-align: center;
}

.feature h3 {
    color: #c49aff;
    margin: 12px 0;
}

footer {
    background: #191326;
    padding: 30px;
    text-align: center;
    color: #aaa0b9;
    margin-top: 50px;
}
</style>
</head>

<body>

<header>
    <div class="logo">✦ ANIMORA</div>
    <a href="../index.html">Ana Sayfa</a>
</header>

<section class="hero">
    <h1>✦ Animora Premium</h1>
    <p>
        Anime ve manga deneyimini bir üst seviyeye taşı.<br>
        Daha fazla özgürlük, daha fazla kişiselleştirme.
    </p>
</section>

<main class="container">

<h2>Üyelik Planını Seç</h2>

<div class="plans">

    <div class="card">
        <h3>Ücretsiz</h3>
        <p>Animora dünyasına giriş yap.</p>
        <div class="price">0 TL</div>

        <ul>
            <li>✓ Anime kataloğu</li>
            <li>✓ Manga kataloğu</li>
            <li>✓ Favori listeleri</li>
            <li>✓ Kullanıcı profili</li>
            <li>✓ Yorum ve puanlama</li>
        </ul>

        <button onclick="selectPlan('Ücretsiz')">
            Ücretsiz Devam Et
        </button>
    </div>

    <div class="card premium">
        <h3>✦ Premium</h3>
        <p>Animora'nın ayrıcalıklı deneyimi.</p>
        <div class="price">Yakında</div>

        <ul>
            <li>✓ Reklamsız deneyim</li>
            <li>✓ Özel profil rozeti</li>
            <li>✓ Özel profil temaları</li>
            <li>✓ Gelişmiş istatistikler</li>
            <li>✓ Kişiselleştirilmiş öneriler</li>
            <li>✓ Özel arayüz seçenekleri</li>
            <li>✓ Premium ayrıcalıkları</li>
        </ul>

        <button onclick="selectPlan('Premium')">
            Premium'u Keşfet
        </button>
    </div>

</div>

<section class="features">

<h2>Premium Ayrıcalıkları</h2>

<div class="feature-grid">

    <div class="feature">
        <div>🌙</div>
        <h3>Özel Temalar</h3>
        <p>Profilini kendi tarzına göre kişiselleştir.</p>
    </div>

    <div class="feature">
        <div>💎</div>
        <h3>Premium Rozet</h3>
        <p>Profilinde özel üyelik rozetini göster.</p>
    </div>

    <div class="feature">
        <div>📊</div>
        <h3>İstatistikler</h3>
        <p>Anime ve manga geçmişini analiz et.</p>
    </div>

    <div class="feature">
        <div>✨</div>
        <h3>Kişiselleştirme</h3>
        <p>Sana özel öneriler ve arayüz seçenekleri.</p>
    </div>

</div>
</section>

</main>

<footer>
    ✦ ANIMORA PREMIUM
    <p>Anime ve manga dünyasının ayrıcalıklı tarafı.</p>
    <p>© 2026 Animora</p>
</footer>

<script>
function selectPlan(plan) {
    if (plan === "Premium") {
        alert("Animora Premium üyeliği yakında aktif olacak!");
    } else {
        alert("Ücretsiz üyelik sistemi yakında aktif olacak!");
    }
}
</script>

</body>
</html>