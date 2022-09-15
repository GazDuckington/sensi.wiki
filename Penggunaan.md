# sensi.database.query
1. read_stop_words()

membaca semua kata yang akan dibuang dalam proses normalisasi

```
output: set
```

1. read_all_training()

membaca semua _dataset training_

```
output: dict
```

1. read_log_likelihood()

membaca semua _likelihood_ sentimen kata (dari _training_)

```
output: dict
```

1. read_log_prior()

membaca nilai _prior_ (nilai _default_) sentimen kata (dari _training_)

```
output: float
```

# sensi.resources.predictor

1. pred_total()

nilai total prediksi, seperti predict_nbc namun terformat dengan 4 nilai desimal.

```python
input: string
output: float
```

1. per_kalimat()

menghitung nilai prediksi per-kalimat (setiap _string_ sebelum tanda titik)

```python
input: string
output:
{
  "kalimat": "kalimat ke-x",
  "skor": nilai sentimen kalimat ke-x,
  "label": label sentimen( 1 = positif, 0 = negatif),
  "perkata": lihat per_kata()
}
```

2. per_kata()

menghitung nilai sentimen setiap kata dalam suatu kalimat

```python
input: string
output:
[
  {
    "kata": kata yang sudah di-normalkan (lihat sensi.resources.processing),
    "skor": nilai sentimen (float),
    "label": label sentimen,
    "freq": jumlah kata dalam kalimat
  }
]
```

# sensi.resources.processing

1. rem_stop()

membuang kata sambung

```python
input: string
output: list of strings
```

1. normalisasi()

me-normalkan _string_

```python
input: string
output: list of strings
```

1. freqs()

menghitung frekwensi _string_

```python
input: string
output: list of tuples
```