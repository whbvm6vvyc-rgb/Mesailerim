MAAŞIM – BRÜTTEN-NETE

Bu paket, yüklediğin Maaşım uygulamasının mevcut dosyaları temel alınarak güncellendi.

GitHub deposunda ana dizindeki dosyaları bu pakettekilerle değiştir:
- index.html
- sw.js

Diğer ikon ve manifest dosyaları korunmuştur.

Yenilikler:
- Alt menüde Ayarlar sekmesinin hemen yanına “Brütten-Nete” sekmesi eklendi.
- Yıl seçiciyle 2026’dan itibaren geçmiş ve sonraki yıllar görüntülenir; Ocak-Aralık ayları yıl bazında arşivlenir.
- Maaş ayarlardaki brüt maaştan otomatik alınır.
- Takvimdeki fazla mesailer, otomatik akşam/gece primleri ve Haziran/Aralık ikramiyeleri aylara otomatik aktarılır.
- 2026 ve 2027 ücret gelir vergisi dilimleri kendi yıl tarifeleriyle kümülatif matraha göre uygulanır. 2028 ve sonrası için resmî tarife eklenene kadar net hesaplama yapılmaz.
- SGK işçi payı %14, işsizlik işçi payı %1, damga vergisi %0,759, SGK tavanı 386.694 TL ve brüt asgari ücret 42.966 TL esas alınır.
- Her ayın brütü, neti, kesintileri ve günlük mesai/otomatik prim kayıtları görüntülenir. Ay bazında brüt maaş geçmişi ayrıca kaydedilebilir. Kaydedilmemiş aylar mevcut Ayarlar brüt maaşını kullanır; geçmiş maaş değiştiyse ilgili ayda düzeltilmelidir.

Veri güvenliği:
- IndexedDB veritabanı adı ve mevcut kayıt yapısı değiştirilmemiştir.
- Mevcut maaş, vardiya, mesai, prim, ikramiye ve ayar kayıtları korunur. Ay bazında kaydedilen geçmiş brüt maaşlar da aynı veritabanında saklanır. Para kayıtlarını temizleme işlemi bu aylık maaş geçmişini de temizler.
- Yüklemeden önce uygulama içinden yedek alman önerilir.

Not: Net tutarlar tahminidir. İşveren bordrosu ve mevzuat uygulamasına göre farklılık gösterebilir.
