# Sürüm geçmişi

Sürüm numarası ana ekranın en altında görünür. Her güncellemede artırılır:
düzeltmelerde son sayı (1.0.1), yeni özelliklerde ortadaki sayı (1.1.0).

## 1.3.0
- Oylama (klasik ve gizli mod, oda ve tek telefon): artık casus sayısı kadar kişi seçilir (2 casus varsa tam 2 kişi, 3 casus varsa 3 kişi). Seçili kişiye tekrar dokunarak seçim geri alınabilir.
- Oy, "Oyu onayla" → "Emin misin?" adımından sonra kesinleşir; "Vazgeç" ile seçime dönülebilir. Tek telefon modunda da sonuç açılmadan önce "Emin misin?" sorulur.
- Sonuç kuralı aynı: oyuncuların kazanması için en çok oy alan casus sayısı kadar kişinin tamamı casus olmalı. Gece Casusu modunda gündüz oylaması eskisi gibi tek kişilik eleme oyudur.

## 1.2.1
- Ekranın açık kalması güçlendirildi: odadaki tüm modlarda (lobi dahil) ekran uyanık tutulur; uygulamaya geri dönülünce kilit otomatik yeniden alınır ve gece/gündüz sayacı hemen yetiştirilir; odadan çıkınca kilit bırakılır.

## 1.2.0
- Yeni mod: **Gece Casusu** (oda modunda, yalnızca Spy Açık ile). Gündüz oyun normal oynanır; gündüz süresi dolunca ev sahibinin telefonu sesli "Gece oldu" der, herkesin ekranı kararır ve gözler kapanır.
- Gece casuslar (birden fazlaysa hepsi, birbirini görerek) sessizce aynı oyuncuyu seçer. Süre dolunca "Uyanın" denir, seçilen oyuncu ölür ve ekranı kırmızı olur. Ortak seçim yoksa ya da seçim yapılmazsa kurban rastgele (casus olmayan, canlı) biri olur.
- Gündüz ve gece süreleri oyun başlamadan seçilir (varsayılan 6 dk / 60 sn).
- Gündüz oylaması: herkes oy verince en çok oy alan oyuncu elenir (günde bir eleme; beraberlikte tekrar oy). Ölüler oy veremez.
- Bitiş: tüm casuslar elenirse oyuncular, canlı normal oyuncu sayısı "casus × 2"ye inerse (1 casus: 3 kişi kalınca) casuslar kazanır. Gece modunda casus sayısı oyuncu sayısına göre sınırlanır (en az 4 oyuncu).
- Ev sahibi cihazında ses (5 dil; Azerice için Türkçe ses yedeği), tüm cihazlarda titreşim ve ekranın açık kalması.
- Yenileme, bağlantı kopması ve ev sahibi devri sırasında faz, ölüler ve seçimler korunur.

## 1.1.2
- Sonuç ekranı yeniden yazıldı: büyük başlık kazananı söyler ("Oyuncular kazandı!" / "Casus kazandı!"), altındaki satır nedenini açıklar. Tek ve çok casus için ayrı metinler, 5 dilde.

## 1.1.1
- Casusun mekânı tahmin ederek oyunu bitirme kuralı tamamen kaldırıldı (kod dahil). Oyun yalnızca herkesin oy vermesiyle biter.
- Mekânlar, Mekân ekle ve Mekân seç ekranlarının üstüne "Geri" düğmesi eklendi; artık en alta inmek gerekmiyor.

## 1.1.0
- Oda: oyuncu artık arka plana geçince, ekran kapanınca, sayfa yenilenince veya internet kısa süre kopunca odadan düşmez. Kopan oyuncu "bağlantı yok" olarak görünür, geri gelince aynı oyuncu olarak devam eder (yinelenen oyuncu oluşmaz).
- Sayfa yenilense de oyuncu aynı odaya, aynı karta ve aynı mesleğe döner (oturum bu cihazda 12 saat saklanır).
- Oyuncu yalnızca kendisi çıkarsa, ev sahibi "Çıkar" derse veya oda biterse odadan çıkar. Ev sahibi 2 dakikadan uzun çevrimdışı kalırsa oyun durumu korunarak başka bir oyuncu ev sahibi olur.
- Oylama zorunlu: tüm oyuncular oy vermeden sonuç açılmaz, ev sahibi oyunu erken bitiremez ("Oylamayı bitir" düğmesi kaldırıldı). Herkes oy verince sonuç otomatik açılır. Her oyuncu bir oy kullanır, oy değiştirilemez; bekleyenler listelenir. Oyun başladıktan sonra katılan oyuncu izleyici olur.
- Dil her ekrandan değiştirilebilir (sağ üstte 🌐 düğmesi); oyun, rol ve kart değişmez, yalnızca metin çevrilir.
- Casus seçimi tarayıcının güvenli rastgele sayı üretecine (crypto) geçti; ev sahibi, giriş sırası veya oyuncu kimliği seçimi etkilemez.
- Mekânlar "dengeli torba" ile seçilir: tüm mekânlar bir kez geldikten sonra karışım yenilenir. Meslekler de her mekânda dönüşümlü dağıtılır.
- İçerik: 5 hayalî mekân (Korsan Gemisi, Süper Kahraman Karargâhı, Zaman Makinesi Laboratuvarı, Perili Köşk, Mars Kolonisi) gerçek karşılığı olan mekânlarla (Kruvaziyer Gemisi, Televizyon Stüdyosu, Bilim Laboratuvarı, Kayak Merkezi, Petrol Platformu) değiştirildi; 40’a yakın anlamsız/şaka rol gerçekçi mesleklerle değiştirildi. Tüm adlar 5 dilde.
- "(sen)" etiketi artık diğer dillerde de çevriliyor.

## 1.0.2
- Kart artık herkes için aynı: casus da diğerleri de aynı sarı kartı ve aynı "Kartın" başlığını görür; ekrana bakarak casus anlaşılamaz (tek telefon ve oda modu).
- Meslekler oyun başında açıkça dağıtılır: aynı mekânda her oyuncuya farklı meslek verilir; gizli casus modunda casusun sahte mesleği gerçek mekânın mesleklerinden biri olmaz.
- Oyuncu sayısından az mesleği olan mekânlar o oyunda seçilmez (özel mekânlar dahil).

## 1.0.1
- Ana ekranın altına kısa bir alt bilgi eklendi: "by Rahimov" (rahimov.tr bağlantılı) ve "Spyfall'dan esinlenilmiştir".

## 1.0.0
- Sürüm numarası eklendi.
- Oda modu: oylama sonuç ekranı, oy sayacı, kapalı mekân listesi, "Oda bulunamadı" kontrolü, ev sahibi devri.
- Hata uyarıları belirgin kırmızı kutuya alındı (isim yazılmadan odaya girilemez).
- Azerbaycanca ve Rusça için yazı tipi düzeltmesi, rozetlerin başlıkla çakışması giderildi.
- 5 dil: Türkçe, İngilizce, Almanca, Azerbaycanca, Rusça.
