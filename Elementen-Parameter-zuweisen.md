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
		* <u>[Elementen Parameter zuweisen](https://github.com/FriendsOfREDAXO/mform/wiki/Elementen-Parameter-zuweisen)</u>
		* [Elementen Optionen zuweisen](https://github.com/FriendsOfREDAXO/mform/wiki/Elementen-Optionen-zuweisen)
		* [Elementen Validierungen zuweisen](https://github.com/FriendsOfREDAXO/mform/wiki/Elementen-Validierungen-zuweisen)
		* [Default-Values definieren](https://github.com/FriendsOfREDAXO/mform/wiki/Default-Values-definieren)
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


# Elementen Parameter zuweisen


Mit der Methode `setParameters` können System-Button-Elementen diverse Parameter zugewiesen werden.


##### Es gibt in der Regel 2 Wege System-Buttons mit Parametern zu versehen:


* Als Wert über den Konstruktor der System-Button-Methode.
* Als Wert über den Konstruktor der `setParameters` Methode.


##### Hinweis:


* Parameter werden als Array dem Konstruktor übergeben.
* Das Übergabe-Array muss nach folgendem Schema Aufgebaut sein: `array('1_name'=>'1_wert', '2_name'=>'2_wert')`


###### Beispiel für Parameterübergaben


```php
  $objForm->addLinkField(1);
  $objForm->setParameters(array('category'=>1,'label'=>'Interner Link'));

  $objForm->addLinkField(2,array('category'=>1,'label'=>'Interner Link'));
  
  $objForm->addMediaField(1);
  $objForm->setParameters(array('types'=>'gif,jpg','preview'=>1,'category'=>4,'label'=>'Bild'));

  $objForm->addMediaField(1,array('types'=>'gif,jpg','preview'=>1,'category'=>4,'label'=>'Bild'));
```

##### Hinweis:


* Das Attribut `Label` ruft die `setLabel` Methode auf.


###### Folgende System-Button-Elemente reagieren auf Parameter:


* System-Button-Elemente
  * `addLinkField`
  * `addLinklistField`
  * `addMediaField`
  * `addMedialistField`


##### Hinweis: 


* Auch wenn Parameter für alle anderen Elemente zugewiesen werden können haben diese jedoch ausschließlich für System-Button-Elemente eine Bedeutung.


###### Zulässige Parameter für Link-, und Linklisten-Buttons:


* `category`, `label`
* Dem zulässigen `label` Attribut kann ein Array oder String übergeben werden.


###### Zulässige Parameter für Media-, und Medialiste-Buttons:

* `types`, `preview`, `category`, `label`
* Dem zulässigen `label` Attribut kann ein Array oder String übergeben werden.