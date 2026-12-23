# X2Insta

Android 8 ve üzeri için X gönderilerini dikey MP4 videolara dönüştürür. Uygulama Türkçedir.

## Kullanım

1. X’te herkese açık gönderinin paylaşım menüsünden X2Insta’yı seç. Hızlı menüden Mesajlar, Akış, Hikâyeler veya Reels’i seç. **Sadece bir kere** tek seferliktir. **Her zaman** seçtiğin hedefi sonraki paylaşımlarda otomatik açar. Instagram’da son onayı sen verirsin.
   Hızlı paylaşım siyah temayı kullanır. Hikâyeler ilk 60 saniyeyi, diğer hedefler tam videoyu alır. Hedef desteklenmezse Instagram menüsü açılır. Tercihi kaldırmak için X2Insta’yı açıp **? → Hızlı seçimi sıfırla** yolunu izle.
   Düzenleme için **Önizle ve düzenle** seçeneğini kullan veya uygulamaya bağlantıyı yapıştır.
2. Siyah, Koyu veya Açık temayı seç. Süre düğmeleri sessiz önizlemenin tam videoyu veya ilk 60 saniyeyi göstermesini sağlar.
3. **Story** ilk 60 saniyeyi, **DM** tam videoyu hazırlar. Video yoksa metin veya fotoğraf 5 saniye gösterilir. Oluşturma sırasında uygulamayı açık tut.
4. Instagram’da Hikâyeler’i veya Mesajlar’ı seçip paylaşımı onayla. Instagram yüklü değilse Android paylaşım sayfası açılır.

Instagram sürümüne göre hedefler değişebilir. Bu pakette Meta App ID yoktur. Uygulama Instagram oturumu, şifre veya alıcı istemez. Geçerli bir Meta uygulama kimliğiyle yeniden derlendiğinde Story işlemi doğrudan hikâye düzenleyicisini açmayı dener.

## Veriler ve sınırlar

- Uygulama yalnızca INTERNET iznini ister. Panoyu sadece yapıştırma düğmesine dokunulduğunda okur.
- t.co kısa bağlantılarını çözer. Gönderi kimliğini herkese açık FxTwitter hizmetine iletir. Avatarlar ve medya X’in medya sunucularından indirilir. [FxTwitter API](https://github.com/FixTweet/FxTwitter/wiki/API) erişimi veya yanıt yapısı değişirse içe aktarma etkilenebilir. Korumalı veya silinmiş gönderiler desteklenmez.
- Ana gönderide MP4 yoksa alıntıdaki MP4’ü seçer. Birden fazla video varsa uygun en yüksek bit hızlı tek MP4 kullanılır. Video yoksa aynı gönderiden en fazla dört fotoğraf yerleştirilir. Tek video için indirme sınırı 1 GiB, her resim için 24 MiB.
- 1080×1920 kartta alıntı en fazla dört satırdır. Olağanüstü uzun ana metin alana sığmadığında üç noktayla kısalır ve önizlemede uyarı çıkar. İndirilemeyen avatar yerine baş harf görünür.
- Media3 Transformer cihazın kodeklerini kullanır. H.264 video ve kaynakta ses varsa AAC ses hedeflenir. Kodlama süresi ve donanım desteği telefona bağlıdır.
- Sadece seçilen çıktı için geçici okuma izni verilir. İndirmeler ve videolar uygulamanın özel önbelleğinde kalır. 24 saati aşan dosyalar bir sonraki açılışta silinir. Kendi paylaşma hakkın olan içerikleri kullan.


