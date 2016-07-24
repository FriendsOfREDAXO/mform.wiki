### Wiki Inhalt


* [Home](https://github.com/FriendsOfREDAXO/mform/wiki)
* [Kurz Doku und Referenz](https://github.com/FriendsOfREDAXO/mform/wiki/Kurz-Doku-und-Referenz)
* Modul-Input Demo
  * [Demo Modul-Input Redaxo 5.x](https://github.com/FriendsOfREDAXO/mform/wiki/Demo-Modul-Input-Redaxo-5.x)
  * [Demo Modul-Input Redaxo 4.5.x](https://github.com/FriendsOfREDAXO/mform/wiki/Demo-Modul-Input-Redaxo-4.5)
  * [Demo Modul-Input Redaxo 4.4.x](https://github.com/FriendsOfREDAXO/mform/wiki/Demo-Modul-Input-Redaxo-4.4.x)
* Grundlagen
  * [Modul Formulare erzeugen](https://github.com/FriendsOfREDAXO/mform/wiki/Modul-Formulare-erzeugen)
  * [Elementzuweisungen](https://github.com/FriendsOfREDAXO/mform/wiki/Elementzuweisungen)
	    * [Elementen Attribute zuweisen](https://github.com/FriendsOfREDAXO/mform/wiki/Elementen-Attribute-zuweisen)
		* [Elementen Parameter zuweisen](https://github.com/FriendsOfREDAXO/mform/wiki/Elementen-Parameter-zuweisen)
		* [Elementen Optionen zuweisen](https://github.com/FriendsOfREDAXO/mform/wiki/Elementen-Optionen-zuweisen)
		* [Elementen Validierungen zuweisen](https://github.com/FriendsOfREDAXO/mform/wiki/Elementen-Validierungen-zuweisen)
		* <u>[Default-Values definieren](https://github.com/FriendsOfREDAXO/mform/wiki/Default-Values-definieren)</u>
		* [Sonstige Zuweisungen](https://github.com/FriendsOfREDAXO/mform/wiki/Sonstige-Zuweisungen)
* Formular Elemente
  * [Text Input und Hidden Elemente](https://github.com/FriendsOfREDAXO/mform/wiki/Text-Input-und-Hidden-Elemente)
  * [Select und Multiselect Elemente](https://github.com/FriendsOfREDAXO/mform/wiki/Select-und-Multiselect-Elemente)
  * [Radio und Checkbox Elemente](https://github.com/FriendsOfREDAXO/mform/wiki/Radio-und-Checkbox-Elemente)
  * [System Button Elemente](https://github.com/FriendsOfREDAXO/mform/wiki/System-Button-Elemente)
  * [Text, HTML und Fieldset Elemente](https://github.com/FriendsOfREDAXO/mform/wiki/Text,-html-und-Fieldset-Elemente)
* Template System
  * [Templates für Modul-Input-Style](https://github.com/FriendsOfREDAXO/mform/wiki/Templates)


***


# Elemente mit Default-Value versehen


Will man einem Formular-Element einen Default-Wert vergeben kann man hierfür die `setDefaultValue` Methode nutzen. Die Konstruktoren einiger Element-Methoden erwarten auch einen Entsprechenden Wert.


##### Es gibt je nach Element 3 Wege um Default-Werte zu setzen:


* Als Wert über den Konstruktor der Element-Methode.
* Als Wert über den Konstruktor der `setDefaultValue` Methode.
* Als Wert über den Konstruktor der `setAttributes` Methode.


##### Hinweis:


* Default-Werte werden als String dem Konstruktor übergeben.


###### Beispiel für Default-Values

```php
  $objForm->addTextField(1);
  $objForm->setLabel('Label Name');
  $objForm->setDefaultValue('Default Value');

  $objForm->addTextField(2,array('label'=>'Label Name','style'=>'width:200px','default-value'=>'DEFAULT VAL'));

  $objForm->addTextField(3,array('label'=>'Label Name','style'=>'width:200px'),'','DEFAULT VAL');
```


###### Default-Values können für folgende Formular-Elemente definiert werden:


* Text-Input- und Hidden-Elemente
  * `addTextField`
  * `addTextAreaField`
* Select-Elemente
  * `addSelectField`
  * `addMultiSelectField`
* Checkbox- und Radio-Elemente
  * `addCheckboxField`
  * `addRadioField`


##### Hinweis:


* Auch wenn Default-Values Elementen zugewiesen werden können welche in der Liste nicht aufgeführt wurden, werden diese jedoch dann nicht im HTML dieser Elemente geschrieben.
* Default-Values von Select-, Radio- und Checkbox-Elemente dürfen nur deren "Key-Werten" entsprechen.