MAASIM – VARDIYA TAKIP | 2026 BRUTTEN NETE GUNCELLEMESI

PAKET ICERIGI
- index.html: Guncel uygulama ve 2026 yillik bordro hesaplama ekrani
- manifest.webmanifest: PWA kurulum tanimi
- sw.js: cevrimdisi destek ve yeni surum onbellegi
- icon-192.png / icon-512.png: Android/PWA simgeleri
- apple-touch-icon.png: iPhone ana ekran simgesi

GITHUB PAGES'E YUKLEME
1. ZIP dosyasini telefonda/Dosyalar uygulamasinda acip klasore cikart.
2. GitHub deponun ana dizinine bu paketteki dosyalari yukle.
3. Var olan index.html, manifest.webmanifest ve sw.js dosyalarini yenileriyle degistir.
4. Uc simge dosyasini da ayni isimlerle yukle/degistir. Depodaki diger dosyalari silme.
5. Commit degisikligini kaydet ve GitHub Pages'in yayinlamasini bekle.

VERI GUVENLIGI VE MEVCUT VERILER
- Yeni kurulumlarda maas varsayilani 0 TL'dir; bu pakette kullaniciya ait maas, mesai veya bordro kaydi gomulu degildir.
- Uygulamanin mevcut IndexedDB veritabani ayni cihaz ve ayni site adresinde korunur. Kod guncellemesi tek basina yerel kayitlari silmez.
- Yine de yuklemeden once uygulama icinden JSON yedegi alman onerilir.
- Supabase esitlemesi kullaniliyorsa hesap/Row Level Security kurallari ayri olarak korunmalidir.

2026 BORDRO HESABI
- 2026 ucret gelir vergisi tarifesi ve 2026 asgari ucret istisnasi kullanilir.
- Kumulatif matrah, aylik SGK/issizlik kesintileri, asgari ucret gelir vergisi ve damga vergisi istisnalari otomatik hesaplanir.
- Aylik mesai, otomatik aksam/gece primi ve Haziran/Aralik ikramiyesi mevcut uygulama kayitlarindan alinmaya devam eder.
- Aylarin brutu degistiyse Yillik Bordro ekraninda o aya ozel brutu gir. Ek brut kazanci yalnizca uygulamada zaten kayitli olmayan odemeler icin kullan.
- Gercek bordro neti ve kesintileri her ay istege bagli girilerek karsilastirilabilir.
- Bu bir tahmini bordro aracidir; isyerine ozel uygulamalar, eksik gecmis ay verileri, yan haklar ve bordro yuvarlamalari fark yaratabilir.
