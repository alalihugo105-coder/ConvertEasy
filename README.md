# ConvertEasy
A f
<! html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ConvertEasy</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f4f5fb;color:#20243a;padding:25px}
header{text-align:center;padding:25px}
h1{font-size:38px;margin:0;color:#6654d9}
header p{color:#777}
main{max-width:500px;margin:30px auto;background:white;padding:25px;border-radius:22px;box-shadow:0 8px 35px #2221}
label{display:block;font-weight:bold;margin:20px 0 8px}
input,select{width:100%;padding:15px;border:1px solid #ddd;border-radius:12px;font-size:17px;background:white}
button{width:100%;padding:15px;margin-top:20px;border:0;border-radius:12px;background:#6654d9;color:white;font-size:17pxfont-weight:bold}
#result{margin-top:25px;text-align:center;font-size:25px;font-weight:bold;color:#6654d9}
footer{text-al
<h1>ConvertEasy</h1>
<p>Le convertisseur unversel gratuit</p>
</header>
<main>
<h2>Convertir une unité</h2>
<label>Catégorie</label>
<select id="category" onchange="updateUnits()">
<option value="length">Longueur</option>
<option value="weight">Poids</option>
<option value="time">Temps</option>
<option value="temperature">Température</option>
<option value="volume">Volume</option>
</select>
<label>Valeur</label>
<input id="value" type="number" value="1">
<label>De</label>
<select id="from"></select>
<label>Vers</label>
<select id="to"></select>
<button onclick="convert()">Convertir</button>
<div id="result">Résultat : 100 cm</div>
</main>
<footer>ConvertEasy © 2026 — Open Source</footer>
<script>
const units={
length:{m:1,km:1000,cm:.01,mm:.001,mile:1609.344,ft:.3048},
weight:{kg:1,g:.001,mg:.000001,t:1000,lb:.453592},
time:{s:1,min:60,h:3600,day:86400},
volume:{L:1,mL:.001,m3:10:{C:1 updateUnits(){letO val="${x}"1&&(""; ();