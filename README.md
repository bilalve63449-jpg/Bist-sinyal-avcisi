# BIST Sinyal Avcısı — grafik arayüzlü deneme sürümü

## Yeni grafik ekranı
- Seçilen hisse için son 70 mumun SVG mum grafiği.
- EMA 9/20/50 çizgileri ve isteğe bağlı EMA200.
- EMA temas koşulu oluşan son mumda AL işareti.
- Grafik, uygulamadaki mevcut veri kümesini kullanır (demo veya kullanıcının yüklediği CSV).

## Veri yükleme
CSV başlıkları: `symbol,time,open,high,low,close,volume`
Her sembol için tercihen en az 201 mum yükleyin. Verinin seçili zaman dilimine ait olduğundan emin olun.

## Önemli sınırlamalar
Bu sürüm hâlâ otomatik BIST veri sağlayıcısına bağlı değildir. Demo verisi sentetiktir; gerçek piyasa verisi değildir. CSV yükleme ile gerçek tarihsel/gecikmeli veride arayüz ve indikatörleri test edebilirsiniz. Tüm BIST hisselerinin otomatik taranması için lisanslı veri kaynağı ve sunucu tarafı entegrasyonu ayrıca geliştirilmelidir. CSV dosyasının varlığı, tüm BIST hisselerinin tarandığı anlamına gelmez.

Grafikteki AL etiketi, yalnızca mevcut mum verisindeki seçilen EMA temas kuralını işaretler. Bu bir işlem önerisi veya kârlılık garantisi değildir.
