For testing we will concentrate on the following datasets:


* Synthetic dataset of 4 rows like the one used in the mockups
* Dataset of [certified products](http://dati.trentino.it/dataset/prodotti-certificati/resource/fe507a10-4c49-4b18-8bf6-6705198cfd42)
* Dataset of [Impianti di risalita](http://dati.trentino.it/dataset/impianti-di-risalita-vivifiemme-2013)


### Tested datasets

|odr version|Dataset name and link|Dataset type|Issues|
|-----------|---------------------|------------|-----|
|0.3.0-p |[Impianti di risalita](http://dati.trentino.it/dataset/impianti-di-risalita-vivifiemme-2013)|csv|no entity is matched, they are all new|
|0.3.0-p |[Prodotti certificati](http://dati.trentino.it/dataset/prodotti-certificati/resource/fe507a10-4c49-4b18-8bf6-6705198cfd42)|csv|all entities are MISSING, nlp and entity extraction don't work, there is error in json creation in last step|

