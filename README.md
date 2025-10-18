# GoogleBigQuery_MachieneLearning_Project

IMDb Film Tahminleri ve Ensemble ML Modeli

Açıklama (Description):
Bu proje, IMDb film verilerini kullanarak bir makine öğrenimi (ML) modeli oluşturmayı ve tahminleri BigQuery üzerinde depolamayı amaçlamaktadır. Proje, aşağıdaki aşamaları kapsamaktadır:

Veri Çekme ve Temizleme (ETL):

Google BigQuery üzerinden IMDb public dataset’inden veri çekildi.

Eksik değerler ve gereksiz kolonlar temizlendi, uygun veri tipleri belirlendi.

Film türü (title_type), puan (average_rating) ve oy sayısı (num_votes) gibi önemli değişkenler seçildi.

Özellik Mühendisliği ve Hazırlık:

Sayısal ve kategorik veriler uygun formata dönüştürüldü.

Train ve test veri setleri ayrıldı.

Makine Öğrenimi Modelleri:

RandomForestClassifier ve GradientBoostingClassifier modelleri oluşturuldu.

Modeller VotingClassifier ile birleştirilerek ensemble tahminler elde edildi.

Doğruluk (accuracy) ve diğer performans metrikleri hesaplandı.

Tahminlerin Kaydedilmesi:

Test seti üzerindeki tahminler, gerçek değerler ve model tahminleri birleştirilerek imdb_predictions.csv dosyasına kaydedildi.

CSV dosyası BigQuery’ye yüklendi ve bigquery-test-dilara-475511.imdb_movies_us.imdb_predictions tablosu oluşturuldu.

Avantajlar ve Kullanım Alanları:

BigQuery üzerinden doğrudan public veri seti kullanılarak veri büyüklüğü ve sorgu süreleri optimize edildi.

Ensemble ML modeli ile yüksek doğruluk sağlandı.

Yüklenen tahmin tablosu, dashboard veya raporlama araçları ile görselleştirilmeye hazır.

Teknolojiler ve Araçlar:

Python, Pandas, scikit-learn

Google Colab

Google BigQuery

Ensemble Learning (VotingClassifier)
