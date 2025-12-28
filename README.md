Bu proje, kolorektal polip segmentasyonu literatüründe yaygın olan U-Net tabanlı yaklaşımlara alternatif olarak, modern YOLOv8 ve YOLOv11 mimarilerinin performanslarını sistematik olarak karşılaştırmaktadır. Kvasir-SEG veri seti üzerinde nano (n) ölçeğinden extra-large (x) ölçeğine kadar toplam 10 farklı model, ceteris paribus (diğer tüm şartlar sabit) prensibiyle eğitilmiş ve analiz edilmiştir.


🎯 Projenin Amacı ve Özgün Değeri

Kolorektal kanserin erken teşhisinde kritik olan polip segmentasyonu için literatür genellikle ağır encoder-decoder (U-Net, PraNet vb.) yapılarına odaklanmaktadır. Bu proje, tek aşamalı (single-stage) tespit ve segmentasyon yeteneğine sahip YOLO modellerinin, tıbbi görüntülemede gerçek zamanlı hız ve yüksek maske hassasiyeti (segmentation accuracy) sunup sunamayacağını araştırmaktadır.

Öne Çıkan Özellikler:

• 🚀 Kapsamlı Karşılaştırma: YOLOv8 ve YOLOv11'in tüm varyantları (n, s, m, l, x) incelenmiştir.

• 🏥 Tıbbi Odak: Modeller sadece bounding box için değil, piksel seviyesinde polip maskeleme (instance segmentation) için optimize edilmiştir.

• 📊 Detaylı Analiz: dfl\_loss, mAP@0.5-0.95 ve convergence hızları üzerinden derinlemesine performans analizi yapılmıştır.

📂 Veri Seti: Kvasir-SEG

• Kaynak: Kvasir-SEG Dataset

• İçerik: Uzman gastroenterologlar tarafından anotelenmiş 1000 adet kolonoskopi görüntüsü ve maskesi.

• Zorluklar: Farklı boyut, şekil ve ışıklandırma koşullarına sahip polipler.

• Ön İşleme: Tüm görüntüler 640x640 piksel çözünürlüğe sabitlenmiş ve standart veri artırma (augmentation) teknikleri uygulanmıştır.

🛠️ Metodoloji ve Eğitim Ortamı

Tüm modeller aşağıdaki donanım ve parametrelerle eğitilmiştir:

• Donanım: NVIDIA RTX 4050 (Küçük Modeller) \& NVIDIA A100 40GB (Large/X-Large Modeller - Google Colab)

• Framework: Ultralytics YOLO

• Epoch: Modellerin tam yakınsaması (convergence) sağlanana kadar.

• Loss Fonksiyonları: box\_loss, seg\_loss, cls\_loss, dfl\_loss.

