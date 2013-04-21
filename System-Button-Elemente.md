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
  * [Radio und Checkbox Elemente](https://github.com/joachimdoerr/mform/wiki/Radio-und-Checkbox-Elemente)
  * <u>[System Button Elemente](https://github.com/joachimdoerr/mform/wiki/System-Button-Elemente)</u>
  * [Text, HTML und Fieldset Elemente](https://github.com/joachimdoerr/mform/wiki/Text,-html-und-Fieldset-Elemente)
* Template System
  * [Templates für Modul-Input-Style](https://github.com/joachimdoerr/mform/wiki/Templates)


***


# System Button Elemente


Die Gruppe der System-Button Elemente enthält alle Redaxo eigenen Link und Medien Buttons, dazu gehören Einzel Buttons und auch Listen Buttons.


### System-Buttons als Formular Elemente


###### Die unterschiedlichen System-Buttons werden jeweils durch ihre eigene Methoden angesteuert, es stehen 4 System-Button Elemente zur Verfügung:


* `addLinkField`
* `addLinklistField`
* `addMediaField`
* `addMedialistField`


Diese 4 Typen können als Formular Elemente eingesetzt werden. Dabei ist zu beachten, dass der Konstruktor der jeweiligen Methode Parameter/Variablen nach folgendem Schema erwartet:


###### Erwartete Übergabewerte der System-Button Methoden:


`(ID, $arrParameters, CAT_ID, $arrAttributes)`


* ID => `1`
* $arrParameters => `array('types'=>'gif,jpg','preview'=>1)`
* CAT_ID => `1`
* $arrAttributes => `array('label'=>'Label Name')`


##### Hinweis:


* Der erste Übergabewerte `id` ist ein Pflichtwert.
* Die weiteren Übergabewerte sind optional.
* Optionen und Attribute können nur als Arrays übergeben werden.
* `label` ist das einzige zulässige Attribut für die System-Button-Elemente.
* Der erste Wert `ID` muss der `REX_VALUE_ID` entsprechen.


###### Link-Button


```php
  $objForm->addLinkField(1,array('label'=>'Link','category'=>2));
```

```php
  $objForm->addLinkField(2,array(), 2, array('label'=>'Link 2'));
```

```php
  $objForm->addLinkField(3);
  $objForm->setCategory(2);
  $objForm->setLabel('Link 3');
```

###### Linklisten-Button


```php
  $objForm->addLinklistField(1,array('label'=>'Linkliste','category'=>2));
```

```php
  $objForm->addLinklistField(2,array(), 2, array('label'=>'Linkliste 2'));
```

```php
  $objForm->addLinklistField(3);
  $objForm->setCategory(2);
  $objForm->setLabel('Linkliste 3');
```


###### Media-Button


```php
  $objForm->addMediaField(1,array('types'=>'gif,jpg','preview'=>1,'category'=>2,'label'=>'Bild'));
```

```php
  $objForm->addMediaField(2,array('types'=>'gif,jpg','preview'=>1), 2, array('label'=>'Bild 2'));
```

```php
  $objForm->addMediaField(3);
  $objForm->setParameters(array('types'=>'gif,jpg','preview'=>1));
  $objForm->setCategory(2);
  $objForm->setLabel('Bild 3');
```


###### Medialisten-Button

```php
  $objForm->addMedialistField(1,array('types'=>'gif,jpg','preview'=>1,'category'=>2,'label'=>'Bild'));
```

```php
  $objForm->addMedialistField(2,array('types'=>'gif,jpg','preview'=>1), 2, array('label'=>'Bild 2'));
```

```php
  $objForm->addMedialistField(3);
  $objForm->setParameters(array('types'=>'gif,jpg','preview'=>1));
  $objForm->setCategory(2);
  $objForm->setLabel('Bild 3');
```


***


### Parameter in System-Button-Elementen


###### Liste aller erlaubten Parameter für System-Button-Elemente:


* Media-Button und Medialist-Button
  * types
  * preview
  * category
  * label
* Link-Button und Linklist-Button
  * category
  * label


###### Hinweis:


* Der Parameter "category" verarbeitet nur numerische Werte.


##### Wiki-Links zum Thema:


* Grundlagen
  * [Elementzuweisungen](https://github.com/joachimdoerr/mform/wiki/Elementzuweisungen)


***


### Attribute in System-Button-Elementen


##### Hinweis:

* `label` ist das einzige zulässige Attribut für die System-Button-Elemente.


##### Wiki-Links zum Thema:


* Grundlagen
  * [Elementzuweisungen](https://github.com/joachimdoerr/mform/wiki/Elementzuweisungen)
  	  * [Elementen Attribute zuweisen](https://github.com/joachimdoerr/mform/wiki/Elementen-Attribute-zuweisen)


***


h2. Kategorie durch die "setCategory" Methode festlegen

Redaxo bietet die Möglichkeit Link-, Linklisten-Buttons oder Media- und Medialisten-Buttons jeweils eine Kategorie zuzuweisen. Es handelt sich bei Link-Buttons um Kategorien aus der Seiten Struktur und bei Media-Buttons um Medienpool-Kategorien welche jeweils durch eine eindeutige ID definiert werden können.

<pre>`  $objForm-> addLinkField(1,'REX_LINK_ID[1]');
  $objForm->setCategory(2);
  $objForm->setLabel('Link');`</pre>

h5. Hinweis:

* Die "setCategory" Methode verarbeitet ausschließlich numerische Werte.