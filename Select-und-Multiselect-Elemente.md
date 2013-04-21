### Wiki Inhalt


* [Home](https://github.com/joachimdoerr/mform/wiki)
* [Kurz Doku und Referenz](https://github.com/joachimdoerr/mform/wiki/Kurz-Doku-und-Referenz)
* Modul-Input Demo
  * [Demo Modul-Input Redaxo 5.x](https://github.com/joachimdoerr/mform/wiki/Demo-Modul-Input-Redaxo-5.x)
  * [Demo Modul-Input Redaxo 4.5.x](https://github.com/joachimdoerr/mform/wiki/Demo-Modul-Input-Redaxo-4.5)
  * [Demo Modul-Input Redaxo 4.4.x](https://github.com/joachimdoerr/mform/wiki/Demo-Modul-Input-Redaxo-4.4.x)
* Grundlagen
  * [Modul Formulare erzeugen](https://github.com/joachimdoerr/mform/wiki/Modul-Formulare-erzeugen)
  * [Elementzuweisungen](https://github.com/joachimdoerr/mform/wiki/Elementzuweisungen)
* Formular Elemente
  * [Text Input und Hidden Elemente](https://github.com/joachimdoerr/mform/wiki/Text-Input-und-Hidden-Elemente)
  * <u>[Select und Multiselect Elemente](https://github.com/joachimdoerr/mform/wiki/Select-und-Multiselect-Elemente)</u>
  * [Radio und Checkbox Elemente](https://github.com/joachimdoerr/mform/wiki/Radio-und-Checkbox-Elemente)
  * [System Button Elemente](https://github.com/joachimdoerr/mform/wiki/System-Button-Elemente)
  * [Text, HTML und Fieldset Elemente](https://github.com/joachimdoerr/mform/wiki/Text,-html-und-Fieldset-Elemente)
* Template System
  * [Templates für Modul-Input-Style](https://github.com/joachimdoerr/mform/wiki/Templates)


***


# Select und Multiselect Elemente


Die Gruppe Select und Multiselect Elemente umschließt alle Select Formular Elemente. Dabei ist vor allem das Multiselect Element in Modul-Input-Formularen eine Neuheit, da dieses dank jQuery ganz ohne komplizierte Modul-Actions auskommt.


## Select-Typen als Formular Elemente


###### Es gibt 2 Select-Typen die bereit gestellt werden, diese werden durch ihre jeweils eigene Methode aufgerufen:


* `addSelectField`
* `addMultiSelectField`


Diese 2 Typen können als Formular Elemente eingesetzt werden. Dabei ist zu beachten, dass der Konstruktor der jeweiligen Methode Parameter/Variablen nach folgendem Schema erwartet:


###### Erwartete Übergabewerte der “addSelectField”, “addMultiSelectField” Methoden:


`(ID, $arrOptions, $arrAttributes, $strSize, $strDefaultValue)`


* ID => `1`
* $arrOptions => `array('1_name'=>'1_wert', '2_name'=>'2_wert')`
* $arrAttributes => `array('label'=>'Label Name's)`
* $strSize => `1` `full`
* $strDefaultValue) => 


##### Hinweis:


* Der erste Übergabewerte `id` ist ein Pflichtwert.
* Die weiteren Übergabewerte sind optional.
* Optionen und Attribute können nur als Arrays übergeben werden.
* Der erste Wert `ID` muss der `REX_VALUE_ID` entsprechen.
* Optionen sind zwingend erforderlich.


### Einfaches Select-Element


###### Optionen und Label werden in der "addSelectField" Methode als $arrOptions und $arrAttributes übergeben:


```php
  $objForm->addSelectField(1,'REX_VALUE[1]',array(1=>'test-1',2=>'test-2'),array('label'=>'Select'));
```


###### Optionen werden durch die "setOptions" Methode definiert und Label durch die "setLabel" Methode erfasst:


```php
  $objForm->addSelectField(2);
  $objForm->setOptions(array(1=>'test-1',2=>'test-2'));
  $objForm->setLabel('Select 2');
```


### Multiselect-Element


```php
  $objForm->addMultiSelectField(1,array(1=>'test-1',2=>'test-2'),array('label'=>'Select'));
```

```php
  $objForm->addMultiSelectField(2);
  $objForm->setOptions(array(1=>'test-1',2=>'test-2'));
  $objForm->setLabel('Select 2');
```


***


## Optionen dem Konstruktor der Select- und Multiselect-Methode übergeben


Damit ein Select oder Multiselect-Feld mit Inhalt erscheint sind Optionen zwingend erforderlich.


### Exemplarische Optionenzuweisungen


```php
  $objForm->addMultiSelectField(1,array(1=>'test-1',2=>'test-2'),array('label'=>'Select'),'full');
```


##### Wiki-Links zum Thema:


* Grundlagen
  * [Elementzuweisungen](https://github.com/joachimdoerr/mform/wiki/Elementzuweisungen)
  	  * [Elementen Optionen zuweisen](https://github.com/joachimdoerr/mform/wiki/Elementen-Optionen-zuweisen)


*** 


## Attribute in Select- und Multiselect-Elementen


### Exemplarische Attributzuweisungen


##### Hinweis:


* Die Attribute werden in den `<select>`-Tag geschrieben.


##### Wiki-Links zum Thema:


* Grundlagen
  * [Elementzuweisungen](https://github.com/joachimdoerr/mform/wiki/Elementzuweisungen)
  	  * [Elementen Attribute zuweisen](https://github.com/joachimdoerr/mform/wiki/Elementen-Attribute-zuweisen)


***


## Größe des Select-Feldes durch "setSize" festlegen


Es ist durch die Methode `setSize` möglich einem Select-Feld eine feste Größe zuzuweisen. Dabei kann man sich für einen nummerishen Wert entscheiden oder via `full` das Feld automatisch berechnen lassen. `full` sorgt dann dafür, dass alle Select-Optionen angezeigt werden. `setSize` ist für einfache Select-Felder als auch für Multi-Select-Felder funktional.


```php
  $objForm->addMultiSelectField(1,array(1=>'test-1',2=>'test-2'),array('label'=>'Select'),'full');
```

```php
  $objForm->addMultiSelectField(2);
  $objForm->setOptions(array(1=>'test-1',2=>'test-2'));
  $objForm->setLabel('Select 2');
  $objForm->setSize(2);
```

##### Hinweis: 


* Es sind ausschließlich nummerische Werte und das Wort `full` erlaubt.
* Die Methode `setSize` wirkt sich nur auf Select-Elemente aus.


##### Wiki-Links zum Thema:


* Grundlagen
  * [Elementzuweisungen](https://github.com/joachimdoerr/mform/wiki/Elementzuweisungen)
  	  * [Sonstige Zuweisungen](https://github.com/joachimdoerr/mform/wiki/Sonstige-Zuweisungen)


***


## Default-Value Text-Input-Elementen zuweisen


### Exemplarische Default-Value-Zuweisungen


##### Wiki-Links zum Thema:


* Grundlagen
  * [Elementzuweisungen](https://github.com/joachimdoerr/mform/wiki/Elementzuweisungen)
  	  * [Default-Values definieren](https://github.com/joachimdoerr/mform/wiki/Default-Values-definieren)