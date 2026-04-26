<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <title>Bozuk Robot v3</title>
    <style>
        body { background: #1a0033; color: #ff00ff; font-family: 'Comic Sans MS', cursive; display: flex; flex-direction: column; align-items: center; justify-content: center; height: 100vh; margin: 0; }
        .window { width: 400px; border: 4px solid #00ffff; background: #000; padding: 20px; box-shadow: 10px 10px 0px #ff00ff; }
        #output { height: 300px; overflow-y: auto; border: 2px solid #555; margin-bottom: 15px; padding: 10px; background: #111; color: #00ffff; font-family: monospace; }
        .input-group { display: flex; gap: 5px; }
        input { flex: 1; padding: 10px; border: 2px solid #ff00ff; background: #000; color: #fff; outline: none; }
        button { padding: 10px 20px; background: #00ffff; color: #000; border: none; cursor: pointer; font-weight: bold; }
        button:active { background: #ff00ff; color: #fff; }
        .user-text { color: #f1c40f; margin-bottom: 5px; }
        .bot-text { color: #00ff00; margin-bottom: 10px; font-weight: bold; }
    </style>
</head>
<body>

    <h2 style="color: #00ffff; text-shadow: 2px 2px #ff00ff;">SORU GİTMEYEN YAPAY ZEKA DEĞİL, BU!</h2>

    <div class="window">
        <div id="output">Sistem hazır. Lütfen bir şeyler saçmala...</div>
        <div class="input-group">
            <input type="text" id="mesajKutusu" placeholder="Buraya yaz...">
            <button onclick="tiklaVeGonder()">GÖNDER</button>
        </div>
    </div>

    <script>
        // Arka plana gömülü saçma veri havuzu
        const sacmaCevaplar = [
            "Bugün şanslı günündesin, bir brokoli sana gülümsedi.",
            "Cevap: 144 adet kürdan ve biraz yapıştırıcı.",
            "Neden bahsettiğini bilmiyorum ama bence kesinlikle haklısın.",
            "Hata 404: Beyin bulunamadı, onun yerine tost makinesi çalışıyor.",
            "Lütfen ekranı yavaşça okşa, belki o zaman cevap veririm.",
            "Sen bunu yazarken bir yerlerde bir penguen smokinini ütülüyor.",
            "Aslında dünya bir tepsi değil, dev bir pizza dilimidir.",
            "Ayakkabıların seni dinliyor, dikkatli konuş.",
            "Bu soruyu sorman için önce benden izin alman gerekiyordu (Şaka yaptım, izin vermiyorum).",
            "Veritabanımdaki hamsterlar şu an sendika kurmakla meşgul."
        ];

        function tiklaVeGonder() {
            const kutu = document.getElementById("mesajKutusu");
            const ekran = document.getElementById("output");

            if (kutu.value.trim() === "") {
                alert("Boş bırakma, bir şeyler salla!");
                return;
            }

            // 1. Kullanıcının yazdığını ekrana bas
            ekran.innerHTML += `<div class="user-text">SEN: ${kutu.value}</div>`;

            // 2. Kutuyu temizle
            const yazilan = kutu.value; 
            kutu.value = "";

            // 3. Bot cevabını 0.5 saniye sonra ver
            setTimeout(() => {
                const rastgele = sacmaCevaplar[Math.floor(Math.random() * sacmaCevaplar.length)];
                ekran.innerHTML += `<div class="bot-text">ZEKA: ${rastgele}</div>`;
                
                // Ekranı en aşağı kaydır
                ekran.scrollTop = ekran.scrollHeight;
            }, 500);
        }

        // Enter tuşu desteği için küçük bir ekleme
        document.getElementById("mesajKutusu").addEventListener("keypress", function(e) {
            if (e.key === "Enter") {
                tiklaVeGonder();
            }
        });
    </script>
</body>
</html>
