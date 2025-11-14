# CustomerSatisfactionWithDecisionTreeRegressor
📌 Customer Satisfaction – Incentive Relationship (Regression Analysis)

Bu proje, müşteri memnuniyeti (Customer Satisfaction) ile firma tarafından verilen teşvik seviyeleri (Incentive) arasındaki ilişkiyi anlamayı amaçlayan bir regresyon modelleme çalışmasıdır.

Veri seti küçük ve tek değişkenli olduğu için farklı makine öğrenmesi modelleri test edilmiş ve performansları değerlendirilmiştir.

📊 1. Veri Seti
Feature	Açıklama
Customer Satisfaction	Standartlaştırılmış müşteri memnuniyeti değeri
Incentive	Verilen teşvik miktarı

Toplam 100 gözlem, tamamen sayısal, temizlik gerektirmeyen bir veri setidir.

📈 2. Veri Keşfi (EDA)

Scatter plot’ta açık şekilde görülüyor:

Değişkenler arasında lineer olmayan (non-linear), hafif eğrisel bir ilişki var.

Customer Satisfaction arttıkça Incentive da artıyor, fakat sabit hızla değil.

Bu gözlem model seçimini belirleyen en kritik nokta.

🧠 3. Denenen Modeller ve Sonuçlar
✔️ A) Decision Tree Regressor (Varsayılan)

İlk test edilen model:

MAE ≈ 1.07

R² ≈ 0.60

Ağaç modeli veriyi belli seviyede yakalıyor ama:

Veriyi keskin bölmelerle açıklıyor,

Küçük ve tek değişkenli veri setlerinde yüksek varyans ve düşük genelleme problemi yaşıyor.

✔️ B) Decision Tree + GridSearchCV (Hyperparameter Tuning)

Kapsamlı bir parametre aralığıyla GridSearchCV uygulandı:

best_params_ = {
    'criterion': 'squared_error',
    'max_depth': 4,
    'max_features': 'sqrt',
    'splitter': 'best'
}


Sonuçlar:

MAE ≈ 0.84

R² ≈ 0.64

Yani model iyileşti ama hala zayıf.

🚨 4. Decision Tree Bu Problem İçin Neden Uygun Değil?

Bu kısmı GitHub’da açıklaman çok önemli, çünkü projen profesyonel görünür.

🔹 1) Veri lineer benzeri + smooth (yumuşak) bir eğri takip ediyor

Decision Tree ise veriyi parça parça, kesikli şekilde modeller. Bu yüzden sürekli değişen regresyon hedeflerinde iyi performans vermez.

🔹 2) Az sayıda feature var

Bir ağaç modeli, yüksek boyutlarda parlıyor.
Tek bir feature ile hiçbir zaman zor bir ilişkiyi modelleyemez.

🔹 3) Küçük veri seti → overfitting riski

100 gözlem bir Decision Tree için çok az.
Bu yüzden model:

Train’de iyi öğreniyor,

Test’te kötü genelleştiriyor.

🔹 4) Daha uygun modeller var

Bu veri yapısı için aşağıdaki modeller doğal olarak daha iyi:

Polynomial Regression

SVR (RBF Kernel)

Random Forest

XGBoost Regressor

🟦 5. Sonuçların Özeti
Model	MAE ↓	R² ↑
Decision Tree (default)	~1.07	~0.60
Decision Tree + GridSearch	~0.84	~0.64

En iyi R² bile sadece %64 başarı sağlıyor, bu da Decision Tree’nin veri yapısına tam uygun olmadığını gösteriyor.
