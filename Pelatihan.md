# _Intro_

Jika _user_ ingin menggunakan _dataset_ sendiri, _user_ harus melakukan proses pelatihan sendiri.
Penggunaan tidak akan mampu menggunakan modul-modul sensi.resources.predictor. Yang tertulis erikut ini adalah contoh.

**Peringatan**: Jangan menggunakan modul-modul dari sensi.resources.predictor jika inging melatih model sendiri!

# Persipan _dataset_

contoh persiapan _dataset_:

```python
dataset = pd.read_csv("training_dataset.csv")
all_pos = dataset[dataset['label'] == 1]
all_neg = dataset[dataset['label'] == 0]

# pembagian dataset training:testing diserahkan kepada pengguna
train_pos = all_pos[:int(len(all_pos)*0.8)]
train_neg = all_neg[:int(len(all_neg)*0.8)]
test_pos = all_pos[-int(len(all_pos)*0.2):]
test_neg = all_neg[-int(len(all_neg)*0.2):]

# dataframe kata
train_x = train_pos.append(train_neg, ignore_index=True)
test_x = test_pos.append(test_neg, ignore_index=True)
# dataframe label
train_y = np.append(np.ones(len(train_pos)), np.zeros(len(train_neg)))
test_y = np.append(np.ones(len(test_pos)), np.zeros(len(test_neg)))
```

# Pelatihan

Tahap-tahap pelatihan:

1. kamus frekwensi

```pyhton
from sensi.resources.sentiment import kamus_freq

kamus_frekwensi = kamus_freq(train_x['text'].tolist(), train_y.tolist())
```

1. nilai _prior_ dan _likelihood_

```python
from sensi.resources.sentiment import hitung_likelihood, hitung_prior

log_prior = hitung_prior(kamus_frek, train_y)
log_likelihood = hitun_likelihood(kamus_frek)
```

nilai-nilai _prior_ dan _likelihood_ akan digunakan untuk mengkalkulasikan nilai sentiment pada tahapan berikutnya.

# Kalkulasi prediksi

```python
from sensi.resources.sentiment import predict_nbc
text = "contoh string input"
predict_nbc(text, log_prior, log_likelihood)
```

_output_ yang akan diberikan adalah _float_. Untuk penggunaan yang lebih canggih, pengguna dapat melihat contoh _source code_ pada sensi.resources.predictor.

# Pengujian

1. Pengujian sederhana model.

```python
from sensi.resources.sentiment import test_nbc

hasil_test = test_nbc(test_x['text'].tolist(), test_y.tolist(), log_prior, log_likelihood)
```

1. Skor F1

kalkulasi skor F1 dapat dibaca pada [artikel ini](https://scribe.citizen4.eu/analytics-vidhya/confusion-matrix-accuracy-precision-recall-f1-score-ade299cf63cd). Lihat juga:

- [pandas crosstab](https://pandas.pydata.org/docs/reference/api/pandas.crosstab.html)
- [pandas-ml](https://pypi.org/project/pandas-ml/)
