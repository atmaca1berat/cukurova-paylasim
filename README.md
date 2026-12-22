# Çukurova'dan Yöresel, paylaşım takvimi

[cukurovadanyoresel.com](https://cukurovadanyoresel.com) hesabının Instagram ve Facebook paylaşımları.

- `paylasim/takvim.json`: ne, ne zaman paylaşılacak
- `paylasim/medya/`: görseller ve videolar
- `paylasim/durum.json`: paylaşılanların kaydı, betik yazar
- `paylasim/paylas.py`: zamanı gelenleri paylaşır; GitHub Actions çalıştırır

```bash
python3 -m unittest discover -s tests
python3 paylasim/paylas.py --dogrula
python3 paylasim/paylas.py --kuru --simdi 2026-12-28T19:31:00+03:00
```

Dosyalar bu depoda elle değiştirilmez; hepsi ayrı bir üretim klasöründen gelir.
