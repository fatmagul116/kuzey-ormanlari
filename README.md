# kuzey-ormanlari


# Kuzey Ormanları'nı Yeniden Yeşertmek

**İstanbul Kuzey Ormanları'nda ağaçlandırmaya uygun alanları gösteren etkileşimli CBS web uygulaması**

🔗 **Uygulamayı aç:** https://fatmagul116.github.io/kuzey-ormanlari/

Fatmagül Kurt · G231210048
Coğrafi Bilgi Sistemleri · Prof. Dr. Nejat Yumuşak · Sakarya Üniversitesi · Aralık 2026

---

## Proje hakkında

İstanbul Kuzey Ormanları, kentin son büyük orman kuşağıdır ve Terkos, Alibeyköy ve Ömerli içme suyu havzalarını barındırır. 2013–2025 arasında çalışma alanındaki dört ilçede (Arnavutköy, Eyüpsultan, Sarıyer, Beykoz) **10.282 ha orman kaybolmuştur**. Kaybın üçte ikisi bugün yapılaşmış değil, otlanmış ya da açık alandır; yani büyük kısmı geri kazanılabilir.

Bu proje şu soruya cevap arar: **Kaybedilen ormanı nerede geri kazanabiliriz?** Uydu görüntüleriyle orman kaybı ölçülmüş, çok kriterli bir CBS analiziyle ağaçlandırmaya uygun alanlar puanlanmış ve sonuçlar herkesin kullanabileceği bir web uygulamasına dönüştürülmüştür.

## Uygulamada neler var?

| Sekme | Ne yapar |
|---|---|
| **Nokta** | Haritada bir yere tıklayınca o noktanın ağaçlandırma uygunluk puanını (0–100), eğimini, 2013'te orman olup olmadığını, en yakın ormana ve en yakın aday alana uzaklığını gösterir |
| **Aday alanlar** | 124 öncelikli aday alanı ilçe ve puana göre süzer, puana, alana ya da gönüllü sayısına göre sıralar; seçilen alana gider |
| **Katkı** | Gönüllü katılım, aday alan önerisi ve sorun bildirimi girilir; kayıtlar haritada görünür ve CSV olarak indirilebilir |
| **Özet** | İlçelere göre uygun alanları, uygunluk sınıflarını ve puanın nasıl hesaplandığını gösterir |

Haritada katmanlar (uygunluk puanı, mevcut orman, kaybedilen orman, aday alanlar) sol alttaki lejanttan açılıp kapatılabilir. Altlık, 23 Temmuz 2025 tarihli Landsat 9 doğal renk görüntüsüdür.

> Bu sürümde katkılar ziyaretçinin kendi tarayıcısında saklanır. Kayıtlar **Katkıları CSV indir** düğmesiyle dışa aktarılıp QGIS'teki veritabanına eklenebilir.

## Veri

| Veri | Kaynak | Tarih | Çözünürlük |
|---|---|---|---|
| Landsat 8 OLI (Collection 2, Level-2) | USGS / Microsoft Planetary Computer | 30.07.2013 | 30 m |
| Landsat 9 OLI-2 (Collection 2, Level-2) | USGS / Microsoft Planetary Computer | 23.07.2025 | 30 m |
| ESA WorldCover v200 | Avrupa Uzay Ajansı | 2021 | 10 m |
| Copernicus DEM GLO-30 | Avrupa Uzay Ajansı | 2021 | 30 m |
| İlçe sınırları, havalimanı, otoyol | OpenStreetMap (QGIS QuickOSM) | 2026 | vektör |

## Yöntem

1. **Ön işleme:** Yüzey yansıması, bulut maskesi (QA_PIXEL), EPSG:32635 (UTM 35N), NDVI · NDWI · NDBI
2. **Sınıflandırma:** Random Forest (150 ağaç), WorldCover'dan otomatik eğitim verisi; 5 sınıf: orman, diğer bitki örtüsü, yapay alan, açık alan/maden, su
3. **Orman kaybı:** 2013'te orman olup 2025'te başka sınıfa geçen pikseller
4. **Çok kriterli uygunluk analizi:** Her aday piksele 0–100 puan

| Ölçüt | Ağırlık |
|---|---|
| 2013'te orman olması (restorasyon önceliği) | %30 |
| Mevcut ormana yakınlık | %25 |
| Eğim (%5–30 en uygun) | %20 |
| Yapılaşmadan uzaklık | %15 |
| Bugünkü arazi örtüsü | %10 |

   Aday alan: 2025'te orman olmayan, diğer bitki örtüsü ya da açık alan; 2013'te orman ya da ormana en fazla 300 m uzakta. Havalimanı çevresi (200 m) ve otoyol çevresi (50 m) dışarıda bırakılmıştır.

5. **Öncelikli aday alanlar:** Puanı ≥ 70, en az 5 ha büyüklüğündeki bitişik alanlar, A001–A124
6. **Doğruluk:** 100 rastgele noktanın yüksek çözünürlüklü görüntüde kör değerlendirmesi (n = 95)

Araçlar: QGIS 4.2, Python (rasterio, geopandas, scikit-learn, scipy), Leaflet 1.9.4

## Sonuçlar

| Gösterge | Değer |
|---|---|
| Orman kaybı (2013–2025) | 10.282 ha (2013 ormanının %16,2'si) |
| Aday alan | 32.595 ha |
| Uygun + çok uygun alan | 13.464 ha |
| Öncelikli aday alan | 124 alan · 2.276 ha |
| En yüksek potansiyel | Arnavutköy (6.707 ha, uygun alanın yarısı) |
| Genel doğruluk | %81,1 (Kappa 0,76) |
| Orman / orman dışı doğruluğu | %95,8 (Kappa 0,88) |

## Dosyalar

| Dosya | Açıklama |
|---|---|
| `index.html` | Uygulamanın tamamı (harita, veriler ve görüntüler dosyanın içinde; internet olmadan da çalışır) |
| `README.md` | Bu açıklama |

## Kısıtlar

- Mülkiyet, imar ve toprak verisi kullanılmamıştır; aday alanlar sahada ve kadastro verisiyle kontrol edilmelidir.
- Ölçüt ağırlıkları literatüre dayalıdır; AHP ve duyarlılık analiziyle iyileştirilebilir.
- 30 m çözünürlükte küçük ağaç yamaları kaçabilir; açık alan sınıfı aktif maden ocaklarını da içerir.

## Kaynaklar ve atıf

- Landsat görüntüleri: U.S. Geological Survey
- ESA WorldCover 10 m 2021 v200 (Zanaga vd., 2022)
- Copernicus DEM GLO-30, © DLR e.V. 2010–2014 ve © Airbus Defence and Space GmbH 2014–2018, Copernicus Programı kapsamında sağlanmıştır
- © OpenStreetMap katkıcıları (ODbL)
- Leaflet © Vladimir Agafonkin (BSD-2)

Bu çalışmada kodların yazımında ve metinlerin düzenlenmesinde yapay zekâ destekli araçlardan yararlanılmıştır.
