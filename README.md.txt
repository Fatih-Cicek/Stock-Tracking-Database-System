# 📦 Relational Stock Tracking Database System (PostgreSQL)

Bu proje, bir işletmenin tedarikçiler, ürünler ve stok hareketleri arasındaki tüm lojistik süreçlerini yönetmek amacıyla sıfırdan tasarlanmış **ilişkisel bir veri tabanı (RDBMS) mimarisidir**. İş mantığı, veri tutarlılığı ve performans optimizasyonları tamamen veri tabanı seviyesinde kurgulanmıştır.

## 🚀 Öne Çıkan Mühendislik Çözümleri
* **Veri Bütünlüğü (Data Integrity):** `Foreign Key` ilişkileri ve `ON DELETE RESTRICT` kısıtlamaları kullanılarak verilerin yetim kalması veya veri tabanında tutarsızlık oluşması engellenmiştir.
* **Performans Kontrolü (VIEW):** Anlık stok durumunu giriş/çıkış hareketleri üzerinden dinamik olarak hesaplayan ve sunucu işlemcisine yük bindirmeden raporlayan karmaşık `v_Stok_Durumu` sanal tablosu kurgulanmıştır.
* **Kurşun Geçirmez Güvenlik (TRIGGER):** `PL/pgSQL` dili kullanılarak, satış esnasında depodaki anlık stoktan daha fazla mal çıkışını (`OUT`) engelleyen ve özel hata fırlatan bir **Tetikleyici (Trigger)** mekanizması kurulmuştur.

## 🗂️ Kullanılan Teknolojiler & Diller
* **Database Engine:** PostgreSQL 17
* **Procedural Language:** PL/pgSQL
* **Management Tool:** pgAdmin 4

## 🛠️ Nasıl Çalıştırılır?
1. Bilgisayarınızda PostgreSQL ve pgAdmin kurulu olduğundan emin olun.
2. `database_setup.sql` dosyasındaki kodları kopyalayın.
3. pgAdmin üzerinde boş bir Query Tool açarak kodları sırayla çalıştırın.