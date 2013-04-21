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
  * [Select und Multiselect Elemente](https://github.com/joachimdoerr/mform/wiki/Select-und-Multiselect-Elemente)
  * <u>[Radio und Checkbox Elemente](https://github.com/joachimdoerr/mform/wiki/Radio-und-Checkbox-Elemente)</u>
  * [System Button Elemente](https://github.com/joachimdoerr/mform/wiki/System-Button-Elemente)
  * [Text, HTML und Fieldset Elemente](https://github.com/joachimdoerr/mform/wiki/Text,-html-und-Fieldset-Elemente)
* Template System
  * [Templates für Modul-Input-Style](https://github.com/joachimdoerr/mform/wiki/Templates)


***


# Radio und Checkbox Elemente


Die Gruppe Radio- und Checkbox-Elemente stellt Checkbox-Formular-Elemente und Radio-Buttons zur Verfügung.


## Radio und Checkboxen als Formular Elemente


###### Eine Radiobuttons Gruppe oder Checkboxen werden jeweils durch ihre eigene Methode aufgerufen:


* `addRadioField`
* `addCheckboxField`


##### Hinweis: 


Zu beachten ist, dass die Checkboxen Methode sich signifikant von der Radiobutton Methode insofern unterscheidet, dass die Radiobuttons Methode alle im `$arrOptions`-Array enthaltenen Reihen-Elemente zu Radiobutton-Felder weiter verarbeitet wo hingegen die Checkbox Methode nur das letzte Reihen-Element zu einem Checkboxen-Feld verarbeitet. Will man mehrere Checkboxen anlegen muss entsprechend oft die Checkbox-Methode bemüht werden, was natürlich auch für Radiobutton-Gruppen gilt.

Beide Typen können als Formular Elemente eingesetzt werden. Dabei ist zu beachten, dass der Konstruktor der jeweiligen Methode Parameter/Variablen nach folgendem Schema erwartet:


###### Erwartete Übergabewerte der “addRadioField”, “addCheckboxField” Methoden:


`(ID, $arrOptions, $arrAttributes, $strDefaultValue)`


* ID => ` 1 `
* $arrOptions => `array('1_name'=>'1_wert', '2_name'=>'2_wert')`
* $arrAttributes => `array('label'=>'Label Name')`
* $strDefaultValue => 


##### Hinweis:


* Der erste Übergabewerte `id` ist ein Pflichtwert.
* Die weiteren Übergabewerte sind optional.
* Optionen und Attribute können nur als Arrays übergeben werden.
* Der erste Wert `ID` muss der `REX_VALUE_ID` entsprechen.
* Optionen sind zwingend erforderlich.


### Radiobutton-Elemente


###### Optionen und Label werden in der "addRadioField" Methode als $arrOptions und $arrAttributes übergeben:


```php
  $objForm->addRadioField(1,array(1=>'test-1',2=>'test-2'),array('label'=>'Radio Buttons'));
```

###### Optionen werden durch die "setOptions" Methode definiert und Label durch die "setLabel" Methode erfasst:


```php
  $objForm->addRadioField(2);
  $objForm->setOptions(array(1=>'test-1',2=>'test-2'));
  $objForm->setLabel('Radio Buttons 2');
```

### Checkboxen-Element


###### Option und Label werden in der "addCheckboxField" Methode als $arrOptions und $arrAttributes übergeben:


```php
  $objForm->addCheckboxField(1,array(1=>'test-1'),array('label'=>'Select'));
```

###### Option wird durch die "setOptions" Methode definiert und Label durch die "setLabel" Methode erfasst:


```php
  $objForm->addCheckboxField(2);
  $objForm->setOptions(array(1=>'test-1'));
  $objForm->setLabel('Select 2');
```


***


## Optionen dem Konstruktor der Radio- und Checkbox-Methoden übergeben


Damit ein Radiobutton- oder Checkbox-Elementen mit Wert erscheint sind Optionen zwingend erforderlich.


### Exemplarische Optionenzuweisungen


```php
  $objForm->addRadioField(1,array(1=>'test-1',2=>'test-2'),array('label'=>'Radio Buttons'));
```

##### Wiki-Links zum Thema:


* Grundlagen
  * [Elementzuweisungen](https://github.com/joachimdoerr/mform/wiki/Elementzuweisungen)
  	  * [Elementen Optionen zuweisen](https://github.com/joachimdoerr/mform/wiki/Elementen-Optionen-zuweisen)


*** 


## Attribute in Radiobutton- oder Checkbox-Elementen


##### Wiki-Links zum Thema:


* Grundlagen
  * [Elementzuweisungen](https://github.com/joachimdoerr/mform/wiki/Elementzuweisungen)
  	  * [Elementen Attribute zuweisen](https://github.com/joachimdoerr/mform/wiki/Elementen-Attribute-zuweisen)
