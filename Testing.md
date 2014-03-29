[Testing the server](Testing#testing-the-server)

[Testing the UI](Testing#testing-the-ui)

[Datasets](Testing#datasets)

### Testing the server

Tests are in _extensions/odrext/tests/server_. They are divided in regular tests and integration tests which end with "ITCase.java".

Tests are written with the TestNG testing framework, which is fully compatible with Maven. To run regular tests:

```

mvn test

```

Integration tests are run with 

```

mvn integration-test

```

or in Netbeans by right clicking on Odr extension _module-> Custom-> Odr integration test_


### Testing the UI

To quickly reach a step for _Impianti di risalita_ dataset, run server in _debug_ mode (not _debug integration_ mode!) and type in javascript console: 

```
Odr.debug.reachImpiantiDiRisalitaStep(X)
```
putting a number from 2 to 7 for X.

Then go to Open project-> select the first project you see. Project in the status at the beginning of the desired step X should appear.

### Datasets

For testing we will concentrate on the following datasets:


* Synthetic dataset of 4 rows like the one used in the mockups
* Dataset of [certified products](http://dati.trentino.it/dataset/prodotti-certificati/resource/fe507a10-4c49-4b18-8bf6-6705198cfd42)
* Dataset of [Impianti di risalita](http://dati.trentino.it/dataset/impianti-di-risalita-vivifiemme-2013)

##### Other interesting datasets:

[Organizzazioni certificate family audit](http://dati.trentino.it/dataset/organizzazioni-certificate-family-audit)

Has many column types, including geographical coordinates