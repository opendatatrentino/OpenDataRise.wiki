OpenRefine Technical Notes
================

[Possibly useful commands](Refine Tech Notes#possibly-useful-commands)

[Interesting plugins](Refine Tech Notes#interesting-plugins)

[OpenRefine Shortcomings](Refine Tech Notes#openrefine-shortcomings)

[XML Import](Refine Tech Notes#xml-import)

___


Refine architecture is described in its own [Refine Architecture](Refine Architecture) page.

XML Import
--------------
We will take as reference the file

[Bollettino meteorologico locale (di Valle)/Bollettino meteorologico locale per l'Alta Valsugana in formato XML](http://www.meteotrentino.it/bollettini/today/locali/Locali_T0409_it.xml)

because it contains tag attributes.

Loading this file into OpenRefine we note fields are parsed into the following table:

<pre>


<previsione>
	<luogo quota="458">Pergine Valsugana (Convento)</luogo>
	<giorno iddata="21/04/2013">
		<porzionegiorno>Pomeriggio</porzionegiorno>
		<ventovel>Moderato</ventovel>
		<ventodir>variabile</ventodir>
		<temperaturaminima unit="gC"/>
		<temperaturamassima unit="gC">13</temperaturamassima>
<icona>http://www.meteotrentino.it/bollettini/today/icometeo/ico2_0_0.png</icona>
		<probprec>media</probprec>
		<quotaneve>2000</quotaneve>
	</giorno>

</pre>


is parsed as (first columns)

| previsione    | previsione - giorno |  previsione - giorno - iddata | previsione - giorno - icona |

When selecting the global previsione node in the preprocess step, "previsione" columns and "previsione - giorno" columns remain empty. There are also many empty rows.


Possibly useful commands
--------------------------
POST /command/core/guess-types-of-column 


Interesting plugins 
-------------------------

**Digitaliser**: Google Refine [extension](https://github.com/OpenRefine/Digitaliser-Google-Refine-extension) for publishing Digitaliser.dk metadata in ADMS format, last updated in 2012:

**Helmut**: [simplified reconciliation service](https://github.com/OpenRefine/helmut). Probably useless for us, still can help to understand how to perform reconciliation. Last changed in 2012.


OpenRefine Shortcomings
--------------------------

todo put affected refine versions

* It's not possible to resize columns
* creating project from Ricette trentine, column names are misaligned with column bodies (todo check zoom)
* Tried exporting in various formats a file semantified with Named-entity recognition plugin by FreeYourMetaData and using Zemanta service, in all the exported files links of found named entites were not preserved, they were only strings. RDF tutrle format didn't have anything except prefixes, but I didn't set the skeleton before 


##### Reconciliation

In general, I think we should remove QA and "By judgement" stuff now. 

In column header->Reconcile:

* Start reconciling... panel
  * allows to delete services. We should disable this "feature"
  * Clicking on a service opens a 'Working...' panel that hangs UI. Not good.
  * In the same panel there are also buttons to "Add standard service" and "Add named sevice". Maybe we should remove them and put them in a separate config panel, or group them under something like "Add service.."
* Facets: better to delete "By judgement"
* QA Facets: delete 
* Actions
  * turn _topic_ to _entity_
  * remove "Discard reconciliation judgement"
* Copy reconciliation data...
  * seems to be just for judgments stuff, better to delete item for now

#### Encoding detection
2.6, d1ce123:  According to [Avian's Blog](http://www.tablix.org/~avian/blog/archives/2011/04/google_refine_tips/), when loading data from a CSV file 
>Refine autodetects its encoding. However it seems to only look at the first few rows. So in the common case 
>where the majority of rows are ASCII it is quite likely all the detection code sees is 7 bit ASCII. In that 
>case it falls back to ISO 8859-1 and will garble, say UTF-8 encoded, strings further down. Right now it is 
>impossible to force an encoding, but by inserting a properly encoded non-ASCII character in the header row 
>you can give the detection logic something to work on. I usually just prepend "ČŽŠ" to a file and it worked 
>so far.

I wonder if this is just for CSVs or also XMLs.


