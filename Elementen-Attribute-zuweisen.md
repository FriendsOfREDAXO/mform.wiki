h3. Wiki Inhalt

* "Home":https://github.com/joachimdoerr/mform/wiki 
* "Kurz Doku und Referenz":https://github.com/joachimdoerr/mform/wiki/Kurz-Doku-und-Referenz
* Modul-Input Demo
** "Demo Modul-Input Redaxo 5.x":https://github.com/joachimdoerr/mform/wiki/Demo-Modul-Input-Redaxo-5.x
** "Demo Modul-Input Redaxo 4.5.x":https://github.com/joachimdoerr/mform/wiki/Demo-Modul-Input-Redaxo-4.5
** "Demo Modul-Input Redaxo 4.4.x":https://github.com/joachimdoerr/mform/wiki/Demo-Modul-Input-Redaxo-4.4.x
* Grundlagen
** "Modul Formulare erzeugen":https://github.com/joachimdoerr/mform/wiki/Modul-Formulare-erzeugen 
** "Elementzuweisungen":https://github.com/joachimdoerr/mform/wiki/Elementzuweisungen 
*** "+Elementen Attribute zuweisen+":https://github.com/joachimdoerr/mform/wiki/Elementen-Attribute-zuweisen
*** "Elementen Parameter zuweisen":https://github.com/joachimdoerr/mform/wiki/Elementen-Parameter-zuweisen
*** "Elementen Optionen zuweisen":https://github.com/joachimdoerr/mform/wiki/Elementen-Optionen-zuweisen
*** "Elementen Validierungen zuweisen":https://github.com/joachimdoerr/mform/wiki/Elementen-Validierungen-zuweisen
*** "Default-Values definieren":https://github.com/joachimdoerr/mform/wiki/Default-Values-definieren
* Formular Elemente
** "Text Input und Hidden Elemente":https://github.com/joachimdoerr/mform/wiki/Text-Input-und-Hidden-Elemente 
** "Select und Multiselect Elemente":https://github.com/joachimdoerr/mform/wiki/Select-und-Multiselect-Elemente 
** "Radio und Checkbox Elemente":https://github.com/joachimdoerr/mform/wiki/Radio-und-Checkbox-Elemente 
** "System Button Elemente":https://github.com/joachimdoerr/mform/wiki/System-Button-Elemente 
** "Text, HTML und Fieldset Elemente":https://github.com/joachimdoerr/mform/wiki/Text,-html-und-Fieldset-Elemente
* Template System
** "Templates für Modul-Input-Style":https://github.com/joachimdoerr/mform/wiki/Templates

hr. 

h1. Elementen Attribute zuweisen

Mit der <code>setAttributes</code> Methode können beliebigen Formular-Elementen Attribute zugewiesen werden.

h6. Im Beispiel werden Label, CSS-Style und CSS-Klassen-Definition durch "setAttributes" definiert:

<pre><code>  $objForm->addTextField(1.1);
  $objForm->setLabel('Label Name');
  $objForm->setAttributes(array('style'=>'width:200px'));
  $objForm->setAttributes(array('class'=>'text_input_feld'));

  $objForm->addTextField(1.2);
  $objForm->setAttributes(array('label'=>'Label Name','style'=>'width:200px','class'=>'text_input_feld'));

  $objForm->addTextField(1.3,array('label'=>'Label Name','style'=>'width:200px','class'=>'text_input_feld'));</code></pre>

h5. Hinweis:

* Das Attribut <code>label</code> ersetzt die <code>setLabel</code> Methode.

h6. Attribute können Folenden Formular-Elementen zugewiesen werden:

* Text-Input- und Hidden-Elemente
** <code>addTextField</code>
** <code>addHiddenField</code>
** <code>addTextAreaField</code>
** <code>addTextReadOnlyField</code>
** <code>addTextAreaReadOnlyField</code>
* Select-Elemente
** <code>addSelectField</code>
** <code>addMultiSelectField</code>
* Checkbox- und Radio-Elemente
** <code>addCheckboxField</code>
** <code>addRadioField</code>
* Strukturelle-Elemente
** <code>addHtml</code>
** <code>addHeadline</code>
** <code>addDescription</code>
** <code>addFieldset</code>

h5. Hinweis:

* Auch wenn Attribute Elementen zugewiesen werden können welche in der Liste nicht aufgeführt wurden, werden diese jedoch dann nicht im HTML dieser Elemente geschrieben.

h6. Zulässigen Attribut Typen:

* Alle möglichen Attribute ausgenommen <code>id</code>, <code>name</code>, <code>type</code>, <code>value</code>, <code>checked</code> und <code>selected</code>.
* Das zulässige <code>validation</code> Attribut muss ein Array übergeben.
