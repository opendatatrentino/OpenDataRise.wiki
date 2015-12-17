For testing we will concentrate on the following datasets:


* Synthetic dataset of 4 rows like the one used in the mockups
* Dataset of [certified products](http://dati.trentino.it/dataset/prodotti-certificati/resource/fe507a10-4c49-4b18-8bf6-6705198cfd42)
* Dataset of [Impianti di risalita](http://dati.trentino.it/dataset/impianti-di-risalita-vivifiemme-2013)


### Tested datasets

|odr version|Dataset name and link|Dataset type|Issues|
|-----------|---------------------|------------|-----|
|0.3.0-p |[Impianti di risalita](http://dati.trentino.it/dataset/impianti-di-risalita-vivifiemme-2013)|csv|no entity is matched, they are all new|
|0.3.0-p |[Prodotti certificati](/prodotti-chttp://dati.trentino.it/datasetertificati/resource/fe507a10-4c49-4b18-8bf6-6705198cfd42)|csv|all entities are MISSING, nlp and entity extraction don't work, there is error in json creation in last step|

### Datasets to be imported

|Dataset name and link|Dataset type|
|---------------------|------------|
|[Osterie tipiche trentine](http://dati.trentino.it/dataset/osterie-tipiche-trentine/resource/d929339a-9e99-4157-8acd-bb223ce32eb4)|csv|
|[Punti di ristoro, ViviFiemme 2013](http://dati.trentino.it/dataset/punti-di-ristoro-vivifiemme-2013)|json|
|[Farmacie nella Provincia di Trento](http://dati.trentino.it/dataset/farmacie-pat/resource/f9c1419a-bdad-4511-bdba-96fcf861c49b)|csv|
|[Strutture di ricovero e cura](http://dati.trentino.it/dataset/strutture-di-ricovero-e-cura/resource/3871de15-5082-4516-b193-e638a34fb90c)|csv|
|[Punti prelievo](http://dati.trentino.it/dataset/punti-prelievo/resource/d9b457b0-8fbd-43ce-a0c4-2ff9178d4e59)|csv|

### Other datasets of interest

|Dataset name and link|Dataset type|Description|
|---------------------|------------|-----------|
|[prodotti tradizionali](http://dati.trentino.it/dataset/prodotti-tradizionali-trentini/resource/b65ef842-f797-4792-a708-58e32d469353)|csv|110 rows, contains lot of text and long descriptions|