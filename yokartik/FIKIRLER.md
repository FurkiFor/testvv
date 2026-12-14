# Haftalık plan — 10–16 Kasım 2026 (öncelikli)

Günlük görev o günün (İstanbul tarihi) satırındaki 3 konuyu bu sırayla kullanır: 12:00 · 17:00 · 21:00.
17:00 slotuna günün en güçlü konusu konuldu. Bir bilgi WebSearch ile doğrulanamazsa aynı kategoriden
havuzdaki başka bir konuyla değiştir ve özette belirt. Kullanılan satırı "✅ <post id>" ile işaretle.

| tarih | 12:00 | 17:00 | 21:00 |
|---|---|---|---|
| 10 Kas Sal | ✅ p_-lgZHvCDXShr Vücut: doğarken ~300 kemik, yetişkinde 206 | ✅ p_zUWdDivyj0Et Tarih: Keops Piramidi yapılırken mamutlar hâlâ yaşıyordu (Wrangel Adası) | ✅ p__uVSl8gP3uZf Uzay: Satürn suya konsa yüzerdi |
| 11 Kas Çar | ✅ p_HuyNsxmfqBFE Hayvan: kutup ayısının derisi siyah, tüyleri şeffaf | ✅ p_VKMYGaA9t-k8 Uzay: şu an gördüğün Güneş 8 dakika önceki Güneş | ✅ p_eMzwCP6J7Q9K Tarih: Oxford Üniversitesi, Aztek İmparatorluğu'ndan eski |
| 12 Kas Per | ✅ p_3yd_XXWZBAPH Tarih: Nintendo 1889'da, Osmanlı döneminde kuruldu (oyun kartı) | ✅ p_CA3CE-4nLLPY Hayvan: ahtapotun 3 kalbi ve mavi kanı var | ✅ p_Eks629efzvs8 Vücut: DNA'n uç uca eklense Güneş'e defalarca gidip gelir |
| 13 Kas Cum | ✅ p__8j_UD24zJko Uzay: Ay her yıl Dünya'dan ~3,8 cm uzaklaşıyor | ✅ p_YDvgnbMTijCi Hayvan: vombatın dışkısı küp şeklinde (17:00'ye alındı) | ✅ p_Fdu6D97erEaS Vücut: mide asidi çinkoyu eritir, mide ~3 günde yenilenir (kan damarı konusunun yerine; 100.000 km rakamı tartışmalı) |
| 14 Kas Cmt | ✅ p_EPfO32gCYG5- (17.11 12:00) 016-bal Hayvan: bal bozulmaz | ✅ p_dFaBYCTZ--Cy (17.11 17:00) 017-fatih Tarih: Fatih 12'sinde tahtta, 21'inde İstanbul | ✅ p_H7W2ApsTZW91 (17.11 21:00) 018-iss Uzay: ISS'te günde 16 gün doğumu |
| 15 Kas Paz | ✅ p_T_FWngqvR6JG (06.12 12:00) 021-beyin Vücut: beyin ~%2 ağırlık, ~%20 enerji | ✅ p_06e8ym9YC9q9 (06.12 17:00) 019-notron Uzay: şeker küpü kadar nötron yıldızı maddesi ~1 milyar ton (NASA: 'bir dağ kadar') | ✅ p_FngapmiqnCut (06.12 21:00) 020-mavibalina Hayvan: bilinen en büyük kalp dakikada 2 kez atabiliyor ("araba boyutu" abartı; ROM/Live Science: 180 kg, golf arabası) |
| 16 Kas Pzt | ✅ p_TWHIgPoundIv (07.12 12:00) 022-fil Hayvan: filler zıplayamaz | ✅ p__OL0ptyZ5v4_ (07.12 21:00) 024-daguerre Tarih: fotoğrafa giren ilk insan (1838, Daguerre) | ✅ p_RfbxdNpsVVb4 (08.12 12:00) 025-yildiztozu Vücut: ağırlığın yarısından fazlası yıldızlarda üretildi |

# Hazır senaryolar (ses bekliyor)

2026-12-09'da yazıldı ve doğrulandı; ElevenLabs kotası bittiği için 09.12, 10.12, 11.12 ve 14.12'de seslendirilemedi. Sıradaki çalışma önce bunları üretsin
(önerilen slot: 12:00 kalp · 17:00 denizanası · 21:00 Jüpiter):
- `scripts/028-kalp.json` — Vücut: kalp günde ~100.000 atış, ~7.500 L kan (1.500 bidon), ömürde ~2,5 milyar atış (~396 kredi)
- `scripts/029-denizanasi.json` — Hayvan: ölümsüz denizanası polipe geri dönüyor (~501 kredi)
- `scripts/030-jupiter.json` — Uzay: Büyük Kırmızı Leke, 1831'den beri gözleniyor, eskiden 3 Dünya sığardı (~424 kredi)

# Konu havuzu (kullanınca LOG.md'ye yaz, buradan sil)

Kural: her gün 3 video, 3 FARKLI kategori. Kategoriler: uzay/bilim · tarih · insan vücudu · hayvanlar/doğa.
Her bilgi en az bir güvenilir kaynakla doğrulanır (NASA, NatGeo, Britannica, üniversite, Live Science vb.).
Tartışmalı ya da "efsane" olduğu bilinen bilgileri (Çin Seddi uzaydan görünür, %10 beyin vb.) KULLANMA —
ancak "yanlış bildiğimiz şey" formatında çürütmek için kullanılabilir.

## Uzay / bilim
- Uzayda iki temiz metal parça birbirine değince kendiliğinden kaynayabilir (soğuk kaynak; ESA ile doğrula)
- Yıldırım kanalı Güneş yüzeyinden yaklaşık 5 kat sıcak (NOAA/NWS ile doğrula)

## Tarih
- Napolyon'a tavşan sürüsü saldırdı (1807) — tek kaynak anı (Thiébault); 'efsane' riski, sağlam kaynak bulunmazsa kullanma
- İbrahim Müteferrika'nın matbaası 1727'de İstanbul'da; Gutenberg'den ~270 yıl sonra (Britannica ile doğrula)
- Osmanlı'nın ilk demiryolu İzmir–Aydın hattı (1856'da başladı; Britannica/TCDD ile doğrula)
- Kanuni Sultan Süleyman ile İngiltere Kraliçesi I. Elizabeth mektuplaştı mı? (Hürrem–Elizabeth değil; III. Murad–I. Elizabeth mektupları; doğrula)
- Kleopatra (yapıldı)

## İnsan vücudu
- ⚠️ Kan damarları ~100.000 km rakamı tartışmalı (eski bir tahmin, yeni hesaplar çok daha kısa) — yalnızca "yanlış bildiğimiz şey" formatında, güncel kaynakla kullan
- Kemik, aynı ağırlıktaki betondan daha dayanıklı
- Gözün saniyede kaç kez kırpılıyor / hayatında yıllarca gözün kapalı geçiyor

## Hayvanlar / doğa
- Penguenler neredeyse yalnızca Güney Yarımküre'de yaşar; doğada kutup ayısıyla hiç karşılaşmazlar (NatGeo ile doğrula)
- Köpekbalıkları ağaçlardan eski (yapıldı)
