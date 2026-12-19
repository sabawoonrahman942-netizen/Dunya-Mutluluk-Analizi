# Dunya-Mutluluk-Analizi

Python, Pandas, NumPy, Matplotlib ve Seaborn ile dünya mutluluk verilerinin analizi.

## Proje hakkında

Kırklareli Üniversitesi Yazılım Mühendisliği bölümü Python Programlama dersi dönem projesidir. Ders kapsamında verilen 158 ülke ve 12 sütundan oluşan veri seti üzerinde betimsel veri analizi yapılmıştır. Toplam 30 analiz ve 15 grafik bulunmaktadır. Makine öğrenmesi veya tahmin modeli kullanılmamıştır.

## Proje dosyaları

| Bölüm | Notebook | Çalışma |
| --- | --- | --- |
| Genel mutluluk ve bölgesel karşılaştırmalar | [Rahman](notebooks/Rahman_Genel_Mutluluk.ipynb) | 10 analiz, 5 grafik |
| Sağlık ve sosyal destek | [Azo](notebooks/Azo_Saglik_ve_Sosyal_Destek.ipynb) | 10 analiz, 5 grafik |
| Özgürlük, cömertlik ve güven | [Nour](notebooks/Nour_Ozgurluk_Comertlik_ve_Guven.ipynb) | 10 analiz, 5 grafik |

[Proje raporu (Word)](report/Dunya_Mutluluk_Proje_Raporu_Teslim_Guncel.docx)

[Veri seti (CSV)](data/World-happiness-report.csv) · [Veri seti hakkında](data/README.md)

## Çalıştırma

1. İlgili notebook'u Google Colab'da açın.
2. Depodaki [`data/World-happiness-report.csv`](data/World-happiness-report.csv) dosyasını indirin ve Colab'ın Dosyalar paneline yükleyin. Dosya yolu `/content/World-happiness-report.csv` olmalıdır.
3. Çalışma zamanı > Tümünü çalıştır seçeneğini kullanın.

Gerekli kütüphaneler: Pandas, NumPy, Matplotlib, Seaborn. Bağımlılıklar `requirements.txt` dosyasında listelenmiştir.

## Veri kaynağı

Ders kapsamında sağlanan CSV, [World Happiness Report 2015, Bölüm 2, Şekil 2.2](https://files.worldhappiness.report/WHR15.pdf#page=16) ile eşleşen ülke sıralamalarını içerir. Veriler 2012–2014 dönemini kapsar. Veri seti bu deponun `data/World-happiness-report.csv` dosyasında yer almaktadır.

**Not:** Bu depo eğitim amaçlıdır ve raporda öğrenci bilgileri bulunmaktadır. Depoyu herkesle paylaşmadan önce kişisel bilgileri ve veri paylaşım izinlerini kontrol edin.

## Grafik çeşitliliği

Her üye 10 analiz ve 5 farklı türde grafik hazırlamıştır.

- Rahman: çubuk, histogram, kutu, saçılım ve pasta grafiği.
- Azo: sütun, pasta, kutu, saçılım ve histogram.
- Nour: çubuk, kutu, saçılım, histogram ve ısı haritası.

Grafikler mevcut sorgu sonuçlarına dayanır. Pasta grafiklerinde payda başlıkta belirtilmiştir. Raporun görselleri notebook çıktılarıyla birlikte güncellenmiştir.
