# Satır sesi için yerel kütüphane

ONNX Runtime 1.24.2'nin (Microsoft, MIT) resmî Android paketinden (`com.microsoft.onnxruntime:onnxruntime-android:1.24.2`)
çıkarılıp gzip ile sıkıştırılmış, değiştirilmemiş dosyalar. Satır, okur "Satır sesini indir" deyince telefonun işlemcisine uygun
ikiliyi buradan, ses modelini Hugging Face'ten indirir ve SHA-256 ile doğrular. **Bu dosyaları silme ya da değiştirme**;
kurulu sürümler bu adresi kullanır.

`arapca-2.1.onnx.gz`: Arapça konuşma modeli, [tiny-voca-arabic v2.1](https://huggingface.co/oddadmix/tiny-voca-arabic-v2.1)
(Apache-2.0; mimari: n4ze3m/tiny-voca). Dosya değiştirilmedi, yalnız sıkıştırıldı. Lisans metni: `LISANS-arapca.txt`.
