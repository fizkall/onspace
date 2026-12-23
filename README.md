# Şasi lazer kesim dosyaları

Kaynak: `KABOOM with Drive Base (Gobilda Motors).step` (`ezyZip.1.zip` içinde).
DXF dosyaları `lazer-kesim/` klasöründedir. Ölçek 1:1, birim mm.

![Önizleme](lazer-kesim/onizleme.png)

## Kesim listesi

| Kalınlık | Parça | Adet | Ölçü (mm) | En küçük delik |
|---|---|---|---|---|
| 2,5 mm | NFR-NG-ESHT-03 | 2 | 400 × 87,5 | Ø3 |
| 2,5 mm | NFR-NG-ESHT-04 | 2 | 400 × 87,5 | Ø3 |
| 2,5 mm | NFR-NG-ESHT-05 | 2 | 400 × 70 | Ø3 |
| 2,5 mm | NFR-NG-ESHT-06 | 1 | 50 × 50 | Ø3 |
| 3 mm | NFR-FTC26-SB-CP-00.7 | 1 | 387,5 × 50 | Ø4 |
| 3 mm | NFR-FTC26-SB-CP-00.9 | 1 | 45 × 25 | Ø4,15 |
| 3 mm | NFR-FTC26-SB-CP-00.10 | 1 | 391,5 × 256,5 | Ø3 |
| 3 mm | NFR-FTC26-SB-CP-00.11 | 1 | 391,5 × 256,5 | Ø4 |
| 6 mm | NFR-FTC26-SB-CP-05.0 | 1 | 237,5 × 143 | Ø3 |

Toplam 9 farklı parça, 12 adet.

## Klasörler

- `lazer-kesim/2_5mm`, `3mm`, `6mm`: her parça ayrı DXF. Dosya adındaki `x2`, o parçadan 2 adet kesileceğini gösterir; dosyada tek parça çizilidir.
- `lazer-kesim/toplu`: aynı kalınlıktaki parçalar, adetleri kadar, 10 mm aralıkla tek DXF'te.
- `lazer-kesim/parca-listesi.csv`: Excel için liste.

Ayrı dosyaları **ya da** toplu dosyaları kullanın, ikisini birden kestirmeyin.

## Kesimciye notlar

- `KESIM` katmanı (kırmızı): boydan boya kesim.
- `KAZIMA` katmanı (mavi): yalnızca CP-00.7'deki "NFR" yazısı, 0,5 mm derinlik. **Kesilmemeli.**
- Kerf payı eklenmedi, ölçüler net parça ölçüsüdür.
- Malzeme modelde tanımlı değil, siparişte belirtilmelidir.
- CP-05.0'da 6 mm levhada 4 adet Ø3 ve 60 adet Ø3,8 delik var. Delik çapı kalınlıktan küçük olduğundan metalde lazerle kesilemeyebilir, matkapla delinmesi gerekebilir.

## 3D baskı

Basılacak parçalar `3d-baski` klasöründe. Adet, boyut ve destek listesi: [3d-baski/README.md](3d-baski/README.md)
