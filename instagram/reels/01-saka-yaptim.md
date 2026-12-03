# Reels 01 — "Şaka yaptım ya!"

- **Plan:** 1. hafta Pazartesi
- **Kitap:** Bölüm 3, "Konuşmak Başka, İletişim Kurmak Başka" ("Şaka mı, kırmak mı?")
- **Hedef kitle:** gençler
- **Hook:** #12 İtiraz ("Şaka yaptım ya!", gençlerin gerçekten kurduğu cümle)
- **Süre:** yaklaşık 27 saniye, 10 vuruş (dakikada 140 kelime varsayımıyla)

## Hook seçenekleri

1. **#12 İtiraz (seçilen):** "Şaka yaptım ya!" Peki neden sadece sen gülüyorsun?
   Ekranda: ŞAKA YAPTIM YA!
2. **#3 Kimse söylemez:** Kimse sana söylemiyor ama "şaka yaptım" demek hiçbir şeyi düzeltmez.
   Ekranda: "ŞAKA YAPTIM" KURTARMAZ
3. **#22 Ters çevirme:** Herkes gülmüyorsa, o şaka değil.
   Ekranda: HERKES GÜLMÜYORSA ŞAKA DEĞİL

1 numarayı seçtim: gençlerin her gün duyduğu cümleyle açılıyor, ilk saniyede
tanınıyor ve videonun son cümlesiyle döngü kuruyor.

## Konuşma metni

```
"Şaka yaptım ya!"
Peki neden sadece sen gülüyorsun?
Herkes gülüyorsa, komiktir.
Bir tek sen gülüyorsan, dur.
"Şaka yaptım" demek, kırılmadığı anlamına gelmez.
Hele konu kilosuysa, kıyafetiyse, ailesiyse.
Önce kendine sor:
"Bunu bana söyleseler hoşuma gider miydi?"
Cevap hayırsa, o şaka değil.
Sence şaka nerede biter? Yorumlara yaz.
```

## Ekran yazıları

| Zaman | Yazı |
| --- | --- |
| 0:00 | ŞAKA YAPTIM YA! |
| 0:02 | PEKİ KİM GÜLÜYOR? |
| 0:05 | HERKES GÜLÜYORSA → KOMİK |
| 0:07 | SADECE SEN → DUR |
| 0:10 | "ŞAKA YAPTIM" ≠ KIRILMADI |
| 0:14 | KİLO · KIYAFET · AİLE |
| 0:18 | BANA SÖYLESELER? |
| 0:21 | HAYIRSA, ŞAKA DEĞİL |
| 0:24 | ŞAKA NEREDE BİTER? 👇 |

Yazılar 1080x1920 karede güvenli alanda kalmalı: üstten 230 pikselin altında,
alttan 480 pikselin üstünde, sağdan 230 piksel boş. Konuşmanın tamamı için
altyazı da ekleyin; çoğu kişi önce sessiz izler.

## Çekim notları

- İlk karede hareket olsun: "Şaka yaptım ya!" cümlesini bir gencin taklidini
  yapar gibi, omuz silkerek söyleyin. Sonra ciddileşip kameraya dönün.
- Her vuruşta kare değişsin: yakın plan, orta plan, yandan açı. Tek telefonla
  çekiyorsanız her cümleyi ayrı çekip art arda kurgulayın.
- 0:10'daki cümle 4 saniyeyi geçiyor. O cümlenin ortasında açı değiştirin.
- Kitap, tanıtım fotoğraflarınızdaki gibi masada görünsün; ama kitaptan
  bahsetmeyin. Bu Reels'in işi yorum toplamak, kitap açıklamada geçecek.
- Görsel kimlik: beyaz zemin, siyah üst; ekran yazıları el yazısı tarzında,
  turuncu ve pembe vurgulu.

## Kontroller

- **Zamanlama (`beats.py`):** 27 saniye, hedef 30. Hook 1,7 saniye. Son cümle
  "şaka" kelimesiyle hook'a döngü kuruyor.
- **Kalan uyarı:** ilk vuruşlarda rakam veya isim yok. Bu konu için doğal; somut
  örnekler (kilo, kıyafet, aile) 0:14'te geliyor.
- **Not:** `hookscore.py` ve `ig-human` puanları İngilizce için ayarlı, Türkçe
  metinde anlamlı değil, kullanılmadı. Tipografi kontrolü temiz: uzun tire,
  kıvrık tırnak ve görünmez karakter yok.
