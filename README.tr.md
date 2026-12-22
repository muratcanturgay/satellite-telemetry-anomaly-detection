# Uydu Telemetrisinde Anomali Tespiti

**Sentetik** uydu telemetrisi (batarya voltajı ve sıcaklık) üzerinde arıza tespiti çalışması. Alçak Dünya yörüngesinde sağlıklı bir uydu simüle ediyor, üç tür arıza ekliyor ve dört dedektör ailesinin bunları ne kadar iyi bulduğunu karşılaştırıyoruz: basit eşikler, Isolation Forest, fizik bilgisine dayalı bir artık dedektörü ve tasarlanmış özelliklerle desteklenen Isolation Forest.

> İngilizce versiyon: [`README.md`](README.md)

## Neden bu proje?

Uydular yörüngeye girdikten sonra pratikte tamir edilemez, bu yüzden yer ekipleri telemetrilerini sorunların erken işaretleri için izler. Bazı arızalar kolay görülür (bir değer aralığın dışına fırlar), bazıları ise saklıdır (yavaş bir kayma, sessizce donan bir sensör). Buradaki soru "hangi algoritma en gösterişli" değil, **her dedektörün her arıza türünü yakalamak için hangi bilgiye ihtiyaç duyduğu**.

## Notebook ne yapıyor?

1. **Sağlıklı telemetriyi simüle eder:** 95 dakikalık 20 yörünge, güneş/gölge döngüsüyle. Güneşte batarya şarj olur ve uydu ısınır; gölgede batarya boşalır ve uydu soğur. İki sensör de rastgele ölçüm gürültüsü taşır.
2. **Üç arıza ekler** ve dedektörlerin hiç görmediği bir cevap anahtarı tutar:
   - Sıcaklık sıçraması (20 dakika, +15 °C)
   - Yavaş batarya bozulması (500 dakika, voltaj en fazla 0.3 V düşer)
   - Donmuş voltaj sensörü (100 dakika, son değerinde takılı kalır)
3. **Dedektörleri karşılaştırır.** Veriden öğrenen her şey (eşikler, beklenen profil, Isolation Forest) ayrı bir sağlıklı eğitim verisi kullanır, düz çizgi sınırı elle belirlenir ve tüm yöntemler aynı şekilde puanlanır:
   - **Eşik:** her sensörün normal aralığı ve güvenlik payı
   - **Düz çizgi (flatline):** voltaj 15 dakika boyunca neredeyse hiç oynamazsa alarm
   - **Isolation Forest;** ham değerlerle ve tasarlanmış özelliklerle
   - **Artık dedektörü:** yörüngenin her dakikasında *beklenen sağlıklı profilden* sapma

## Sonuçlar

### Sağlıklı telemetri

![Sağlıklı telemetri](plots_tr/telemetri_saglikli.png)

### Arıza eklenmiş telemetri

![Arıza eklenmiş telemetri](plots_tr/telemetri_arizali.png)

### Dedektör karşılaştırması

![Dedektör karşılaştırması](plots_tr/dedektor_karsilastirmasi.png)

```
                   Sıcaklık sıçraması  Yavaş batarya bozulması  Donmuş voltaj sensörü  Genel yakalama %  Yanlış alarm
Yöntem                                                                                                               
Eşik                            100.0                     37.4                    0.0              33.4             0
Eşik + düz çizgi                100.0                     37.4                   87.0              47.4             0
IF (ham)                        100.0                     73.2                   12.0              64.2            18
IF (tasarlanmış)                 55.0                     79.8                   86.0              80.0            24
Artık + düz çizgi               100.0                     88.8                   97.0              90.5             0
```

*IF = Isolation Forest (contamination = 0.01). Yüzdeler yakalanan arıza dakikası oranıdır; yanlış alarm, alarm verilen sağlıklı dakikadır.*

### Temel bulgular

- **Hiçbir dedektör tek başına her arızayı kapsamıyor.** Eşik değer tabanlı arızayı (sıçrama), düz çizgi kontrolü donmuş sensörü, artık dedektörü ise yavaş bozulmayı yakalıyor.
- **Doğru bilgi, daha karmaşık modeli geçti.** Artık + düz çizgi birleşimi arıza dakikalarının %90.5'ini 0 yanlış alarmla yakaladı; tasarlanmış özellikli Isolation Forest ise %80.0'ini 24 yanlış alarmla yakaladı. Isolation Forest rastgele kesimlerini sadece eğitimde görülen aralığın içinde yapar, bu yüzden bu aralığın çok ötesindeki bir değeri "daha da anormal" diye puanlayamaz ve güçlü sapma sinyali diğer özellikler arasında sulanır.
- **Hassasiyet ile yanlış alarm ödünleşiyor.** Daha hassas bir Isolation Forest (yüksek `contamination`) daha çok arıza yakalıyor ama daha çok yanlış alarm veriyor.

## Sınırlamalar

- **Sentetik veri:** Her yörünge birbirinin aynısı, bu yüzden beklenen profil kusursuz oturuyor. Gerçek telemetri daha dağınıktır (değişen yükler, mevsimler), bu da artık yaklaşımını zorlaştırır ve öğrenme tabanlı yöntemleri öne çıkarabilir.
- Her arızadan bir örnek var; sonuçlar arıza olayı başına değil **dakika başına** sayılıyor ve tespit gecikmesi analiz edilmedi.
- **Hiperparametre ayarı ve ayrı bir doğrulama seti yok.** `K = 4`, 15 dakikalık pencere ve 0.002 V düz çizgi eşiği yaygın uygulamalara göre seçildi, ancak geliştirme sırasında birkaç K değerine ve özellik setine test verisi üzerinde de bakıldı; bu yüzden sayılar tamamen dokunulmamış bir sınavın sonucu değil.
- İlk yörünge ısınma turu olarak kabul edilip eğitimde ve değerlendirmede yok sayıldı.

## Çalıştırma

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
jupyter notebook satellite_anomaly_detection_tr.ipynb
```

Ya da notebook'u Google Colab'a yükleyip *Tümünü çalıştır* diyebilirsiniz. Tüm çıktılar tekrarlanabilir: rastgele sayı üreteçleri sabit tohum kullanır.

## Yazar

Muratcan Turğay — Elektrik-Elektronik Mühendisliği öğrencisi,
Van Yüzüncü Yıl Üniversitesi. [GitHub](https://github.com/muratcanturgay)
