# Göğüs Radyografilerinde Zatürre (Pneumonia) Teşhisi İçin ViT ve Geleneksel ML Yöntemlerinin Karşılaştırmalı Analizi
---

## 📁 Proje Klasör Mimarisi

```text
Pneumonia-Detection-ViT-vs-ML/
├── .gitignore         # Büyük veri setlerini ve lokal önbellekleri engelleme için kullanılır.
├── requirements.txt   # Projenin çalışması için gerekli kütüphane ve sürüm listesi
├── README.md          # Proje tanıtım ve kurulum dokümantasyonu
├── chest_xray/        # [Yerel Klasör] Orijinal X-Ray veri seti dizini (Train/Test)
└── src/               # Kaynak kodlar dizini
     ├── classical_ml.py  # HOG öznitelik çıkarımı ve RBF tabanlı SVM sınıflandırma kodu
     └── vit_model.py     # Önceden eğitilmiş ViT mimarisi transfer öğrenme ve fine-tune kodu


# Aşağıdaki komutlar sırayla çalıştırılmalıdır.

#1. Gereksinimler olan requirements.txt dosyasında yer alan kütüphanelerinin kurulumu için "pip install -r requirements.txt" komutunu çalıştırınız.

#2. Orijinal benchmark veri setini "https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia" adresinden indiriniz ve
    İndirdiğiniz arşiv dosyasını arşivden çıkararak chest_xray klasörünü projenin kök dizinine yerleştiriniz.

#3. Geleneksel Makine Öğrenmesi modelini işlemek için "python src/classical_ml.py" komutunu çalışıtırınız.

#4. ViT modelini işlemek için "python src/vit_model.py" komutunu çalıştırınız.
