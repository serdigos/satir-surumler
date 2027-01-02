# Satır sesi için yerel kütüphane

ONNX Runtime 1.24.2'nin (Microsoft, MIT) resmî Android paketinden (`com.microsoft.onnxruntime:onnxruntime-android:1.24.2`)
çıkarılıp gzip ile sıkıştırılmış, değiştirilmemiş dosyalar. Satır, okur "Satır sesini indir" deyince telefonun işlemcisine uygun
ikiliyi buradan, ses modelini Hugging Face'ten indirir ve SHA-256 ile doğrular. **Bu dosyaları silme ya da değiştirme**;
kurulu sürümler bu adresi kullanır.

`arapca-2.1.onnx.gz`: Arapça konuşma modeli, [tiny-voca-arabic v2.1](https://huggingface.co/oddadmix/tiny-voca-arabic-v2.1)
(Apache-2.0; mimari: n4ze3m/tiny-voca). Dosya değiştirilmedi, yalnız sıkıştırıldı. Lisans metni: `LISANS-arapca.txt`.

`hareke-1.onnx.gz`: Arapça hareke ve i'rab modeli, [Tashkeel-v3](https://huggingface.co/ahmedsamirtarjama/Tashkeel-v3) (Ahmed Samir, Apache-2.0;
MARBERTv2 üzerine; alınan kopya: gyoom-sa/Tashkeel-v3). Değiştirildi: ONNX'e çevrildi, 4 bite küçültüldü, kullanılmayan sözlük girdileri atıldı.
Lisans metni: `LISANS-arapca.txt` (Apache-2.0).

`hareke-2.onnx.gz` (1.68'den beri): aynı modelin harekeli açık metinlerle (Abdou/arabic-tashkeel-dataset, MIT; ImruQays/Alukah-Arabic ve
riotu-lab/tashkeel-arabic-sentences, CC BY) yeniden eğitilmiş hâli. Lisans metni: `LISANS-arapca.txt` (Apache-2.0).

`arapca-ses-1a.bin.gz`, `arapca-ses-1b.bin.gz`: doğal Arapça konuşma modeli, [Pokka Mini](https://huggingface.co/bgub/pokka) (Apache-2.0;
Kyutai Mimi üzerine, CC BY 4.0). Değiştirildi: yalnız Arapça okumaya yeten kısmı alındı, GitHub'ın dosya sınırı için ikiye bölündü.
`arapca-ses-1-arm64-v8a.so.gz`: modeli çalıştıran kitaplık; aynı projenin `pokka-core` motorundan (Apache-2.0) Satır için derlendi.
`arapca-ses-2-arm64-v8a.so.gz`: aynı kitaplığın Satır 1.26.1 ve 1.27 için olanı (motora küçük bir yama eklendi: bilinen konuşmanın devamını üretme, telefon işlemcisinde hız).
`arapca-ses-3-arm64-v8a.so.gz`: Satır 1.27.1 – 1.37.0 için olanı (cümle sonu kesilmez, hazır ses boldayken işlemciyi yormadan çalışır).
`arapca-ses-4-arm64-v8a.so.gz`: Satır 1.37.1 için olanı (ses cümle ortasında başka sese kayınca geri dönüp yeniden okur, cümle bitmeden durmaz).
`arapca-ses-5-arm64-v8a.so.gz`: Satır 1.37.2 ve sonrası için olanı (tek bir hece incelince de geri dönüp yeniden okur).
Lisans metni: `LISANS-arapca.txt` (Apache-2.0).
