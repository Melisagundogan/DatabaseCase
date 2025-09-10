# DatabaseCase
Soru 1 
1. Performans düşüşü nedenleri:
Tablo 5 yılda milyonlarca satıra ulaştığı için sorgular yavaşladı.
Index eksikliği (HastaId, IslemTarihi gibi).
Aciklama (NVARCHAR 500) gibi büyük kolonların tabloda durması.
Arşivleme yapılmaması.
2. İyileştirme önerileri:
HastaId, IslemTarihi üzerine index eklemek.
Eski kayıtları arşiv tabloya taşımak.
Partitioning (yıl/ay bazlı).
Büyük kolonları ayrı tabloya almak.
3. Doğru yaklaşım mıydı?
İlk yıllarda pratikti ama uzun vadede hatalı.
Baştan itibaren partitioning ve arşivleme planlanmalıydı.


Soru 2 
Sorgu:
SELECT * 
FROM HastaKayit 
WHERE LOWER(AdSoyad) LIKE '%ahmet%' AND YEAR(KayitTarihi) = 2024
1. Performans sorunları:
LOWER(AdSoyad) index kullanmaz.
YEAR(KayitTarihi) indexi devre dışı bırakır.
SELECT * gereksiz kolon çeker.
2. İyileştirme:
AdSoyad için computed column ve index oluşturmak.
Tarihi şu şekilde filtrelemek:
WHERE KayitTarihi >= '2024-01-01' AND KayitTarihi < '2025-01-01'
Gereksiz kolonları çekmemek.
3. Uygulama tarafı:
Full-text search kullanmak.
Kullanıcıya autocomplete veya filtre ile arama yaptırmak.


Soru 3
1. Yıllara ve ürünlere göre toplam satış ve adet:

SELECT 
    YEAR(S.SatisTarihi) AS Yil,
    U.UrunAdi,
    SUM(S.Adet * U.Fiyat) AS ToplamSatisTutari,
    SUM(S.Adet) AS ToplamAdet
FROM Satis S
JOIN Urun U ON S.UrunID = U.UrunID
GROUP BY YEAR(S.SatisTarihi), U.UrunAdi
ORDER BY Yil, U.UrunAdi;


2. Her yıl en yüksek satış yapan ürün:

WITH YillikSatis AS (
    SELECT 
        YEAR(S.SatisTarihi) AS Yil,
        U.UrunAdi,
        SUM(S.Adet * U.Fiyat) AS ToplamSatisTutari
    FROM Satis S
    JOIN Urun U ON S.UrunID = U.UrunID
    GROUP BY YEAR(S.SatisTarihi), U.UrunAdi
)
SELECT Y1.*
FROM YillikSatis Y1
WHERE Y1.ToplamSatisTutari = (
    SELECT MAX(Y2.ToplamSatisTutari) 
    FROM YillikSatis Y2
    WHERE Y1.Yil = Y2.Yil
);


3. Hiç satılmamış ürünler:

SELECT U.UrunAdi
FROM Urun U
LEFT JOIN Satis S ON U.UrunID = S.UrunID
WHERE S.UrunID IS NULL;
