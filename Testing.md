[Testing the UI](Testing#testing-the-ui)

[Datasets](Testing#datasets)







##### Other interesting datasets:

[Organizzazioni certificate family audit](http://dati.trentino.it/dataset/organizzazioni-certificate-family-audit)

Has many column types, including geographical coordinates

### Testing the UI

To quickly reach a step for _Impianti di risalita_ dataset, run server in _debug_ mode (not _debug integration mode_!) and type in javascript console: 

```
Odr.debug.reachImpiantiRisalitaStep(X)
```
putting a number from 2 to 7 for X.

Then go to Open project-> select the first project you see. Project in the status at the beginning of the desired step X should appear.

### Datasets

For testing we will concentrate on the following datasets:


* Synthetic dataset of 4 rows like the one used in the mockups
* Dataset of [certified products](http://dati.trentino.it/dataset/prodotti-certificati/resource/fe507a10-4c49-4b18-8bf6-6705198cfd42)
* Dataset of [Impianti di risalita](http://dati.trentino.it/dataset/impianti-di-risalita-vivifiemme-2013)
