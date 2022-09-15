# sensi.database.query
1. read_stop_words()

membaca semua kata yang akan dibuang dalam proses normalisasi

`output: set`

1. read_all_training()

membaca semua _dataset training_

`output: dict`

1. read_log_likelihood()

membaca semua _likelihood_ sentimen kata (dari _training_)

`output: dict`

1. read_log_prior()

membaca nilai _prior_ (nilai _default_) sentimen kata (dari _training_)

`output: float`