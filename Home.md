# Quickstart

## Instalasi
```sh
pip install sensi
```
## Penggunaan
Terdapat 3 buah model siap pakai, semuany berupa fungsi. Berikut contoh-contoh penggunaannya:

1. Analisis per kata & perkalimat
```python
from sensi import per_kata, per_kalimat
contoh = "ini kalimat contoh, setiap tanda titik. dibaca sebagai akhir kalimat."

print(per_kata(contoh))
print(per_kalimat(contoh))
```
2. Fungsi analisis dasar

Fungsi-fungsi diatas dibuat dengan menggunakan metode dibawah:

```python
from sensi import read_log_likelihood, read_log_prior, predict_nbc

logprior = read_log_prior()
loglikelihood = read_log_likelihood()
text = "buruk"

print(predict_nbc(text, logprior, loglikelihood))
```