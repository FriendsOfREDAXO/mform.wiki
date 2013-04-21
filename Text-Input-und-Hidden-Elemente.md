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
  * <u>[Text Input und Hidden Elemente](https://github.com/joachimdoerr/mform/wiki/Text-Input-und-Hidden-Elemente)</u>
  * [Select und Multiselect Elemente](https://github.com/joachimdoerr/mform/wiki/Select-und-Multiselect-Elemente)
  * [Radio und Checkbox Elemente](https://github.com/joachimdoerr/mform/wiki/Radio-und-Checkbox-Elemente)
  * [System Button Elemente](https://github.com/joachimdoerr/mform/wiki/System-Button-Elemente)
  * [Text, HTML und Fieldset Elemente](https://github.com/joachimdoerr/mform/wiki/Text,-html-und-Fieldset-Elemente)
* Template System
  * [Templates für Modul-Input-Style](https://github.com/joachimdoerr/mform/wiki/Templates)


***


# Text-Input- und Hidden-Elemente


Die Gruppe Text-Input- und Hidden-Elemente umschließt alle Texteingabe-Formular-Elemente durch welche Text-Strings erfasst werden können.


## Input-Typen als Formular-Element


###### Unterschiedliche Input-Typen werden durch jeweils ihre eigene "Methoen" angesteuert, es gibt 5 Typen:


* `addTextField`
* `addHiddenField`
* `addTextAreaField`
* `addTextReadOnlyField`
* `addTextAreaReadOnlyField`


Diese 5 Typen können als Formular-Elemente eingesetzt werden. Dabei ist zu beachten, dass der Konstruktor der jeweiligen Typen-Methode Parameter, Variablen, Default-Values und Validierungen nach folgenden Schemen erwartet: 


###### Erwartete Übergabewerte der "addTextField", "addTextAreaField" Methoden:


`(ID, $arrAttributes, $arrValidations, $strDefaultValue)`


###### Erwartete Übergabewerte der "addHiddenField", "addTextReadOnlyField", "addTextAreaReadOnlyField" Methoden:


`(ID,$strDefaultValue,$arrAttributes)`


###### Exemplarische Übergabewerte:


* ID => `1`
* $arrAttributes => `array('label'=>'Label Name')`
* $arrValidations => `array('key'=>'Validation')`
* $strDefaultValue => `'Default-Value'`


##### Hinweis:


* Der erste Übergabewert `ID` ist ein Pflichtwert.
* Die weiteren Übergabewerte sind optional.
* Attribute können nur als Array übergeben werden.
* Der erste Wert `ID` muss der `REX_VALUE_ID` entsprechen.


### Einfaches Text-Input-Element


###### Label und CSS-Style werden in der "addTextField"-Methode als $arrAttributes übergeben:


```php
  $objForm->addTextField(1.1,array('label'=>'Label Name','style'=>'width:200px'));
```


###### Label und CSS-Style sind durch die "setAttributes"-Methode erfasst:


```php
  $objForm->addTextField(1.2);
  $objForm->setAttributes(array('label'=>'name','style'=>'width:200px'));
```


###### Label wird durch die "setLabel"-Methode und CSS-Style durch die "setAttributes"-Methode erfasst:


```php
  $objForm->addTextField(1.3);
  $objForm->setAttributes(array('style'=>'width:200px'));
  $objForm->setLabel('Name');
```


### Hidden-Input-Element


```php
  $objForm->addHiddenField(2.1,'Hidden Value Wert');
```


### Readonly-Input-Elemente


```php
  $objForm->addTextReadOnlyField(2.2,'Readonly Value Wert',array('label'=>'Text Readonly','style'=>'width:200px'));
  $objForm->addTextAreaReadOnlyField(2.3,'Readonly Value Wert',array('label'=>'Textarea Readonly','style'=>'width:300px;height:180px');
```


### Textarea-Element


```php
  $objForm->addTextAreaField(3.1,array('label'=>'Textarea','style'=>'width:300px;height:180px'));
```


***


## Attribute Text-Input- und Hidden-Elementen zuweisen


### Exemplarische Attributzuweisungen


###### Im Beispiel werden Label, CSS-Style und CSS-Klassen-Definition dem Konstruktor der Input-Methode zugewiesen:


```php
  $objForm->addTextField(4,array('label'=>'Text','style'=>'width:200px','class'=>'text_input_feld'));
```


###### Im Beispiel werden CSS-Style und CSS-Klassen-Definition durch die "setAttributes" Methode dem Element zugewiesen:


```php
  $objForm->addTextField(5);
  $objForm->setAttributes(array('style'=>'width:200px','class'=>'text_input_feld'));
```


###### Im Beispiel werden CSS-Style und CSS-Klassen-Definition jeweils durch die "setAttributes" Methode dem Element zugewiesen:


```php
  $objForm->addTextField(6);
  $objForm->setAttributes(array('style'=>'width:200px'));
  $objForm->setAttributes(array('class'=>'text_input_feld'));
```


##### Wiki-Links zum Thema:


* Grundlagen
  * [Elementzuweisungen](https://github.com/joachimdoerr/mform/wiki/Elementzuweisungen)
  	  * [Elementen Attribute zuweisen](https://github.com/joachimdoerr/mform/wiki/Elementen-Attribute-zuweisen)


***


## Validierungen Text-Input-Elementen zuweisen


### Exemplarische Validierungszuweisungen


###### In dem Beispiel werden Email- und Empty-Validierungen durch Aufruf der "setValidations" Methode dem Element zugewiesen:


```php
  $objForm->addTextField(1);
  $objForm->setLabel('Label Name');
  $objForm->setAttributes(array('style'=>'width:200px'));
  $objForm->setValidations(array('compare','empty'));
```


###### In dem Beispiel werden Label, CSS-Style und Validierungen mit der “setAttributes” Methode dem Element zugewiesen:


```php
  $objForm->addTextField(2);
  $objForm->setAttributes(array('label'=>'Label Name','validation'=>array('compare','empty')));
```


###### In dem Beispiel werden Label, CSS-Style und Validierungen dem Konstruktor der Input-Methode zugewiesen:


```php
  $objForm->addTextField(3,array('label'=>'Label Name','style'=>'width:200px','validation'=>array('compare','empty')));
```


##### Wiki-Links zum Thema:


* Grundlagen
  * [Elementzuweisungen](https://github.com/joachimdoerr/mform/wiki/Elementzuweisungen)
  	  * [Elementen Validierungen zuweisen](https://github.com/joachimdoerr/mform/wiki/Elementen-Validierungen-zuweisen)


***


## Default-Value Text-Input- und Hidden-Elementen zuweisen


### Exemplarische Default-Value-Zuweisungen


##### Wiki-Links zum Thema:


* Grundlagen
  * [Elementzuweisungen](https://github.com/joachimdoerr/mform/wiki/Elementzuweisungen)
  	  * [Default-Values definieren](https://github.com/joachimdoerr/mform/wiki/Default-Values-definieren)