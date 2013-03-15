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
*** "Elementen Attribute zuweisen":https://github.com/joachimdoerr/mform/wiki/Elementen-Attribute-zuweisen
*** "Elementen Parameter zuweisen":https://github.com/joachimdoerr/mform/wiki/Elementen-Parameter-zuweisen
*** "+Elementen Optionen zuweisen+":https://github.com/joachimdoerr/mform/wiki/Elementen-Optionen-zuweisen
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

h1. Elementen Optionen zuweisen

Mit der Methode <code>addOptions</code> können Formular-Elementen diverse Parameter zugewiesen werden.

h6. Folgende Select- und Checkbox-Elemente benötigen zwingend Optionen:

* Select-Elemente
** <code>addSelectField</code>
** <code>addMultiSelectField</code>
* Checkbox- und Radio-Elemente
** <code>addCheckboxField</code>
** <code>addRadioField</code>

h5. Hinweis:

* Auch wenn Optionen anderen Elemente zugewiesen werden können haben diese jedoch ausschließlich für Select- und Checkbox-Elemente eine Bedeutung. 
* Select- und Checkbox-Elemente benötigen Optionen zwingend, werden keine zugewiesen, wird das Formular-Element nicht erzeugt.

h6. Optionen für Select- oder Checkboxen setzen

<pre><code>  $objForm->addSelectField(2.1);
  $objForm->addOptions(array(1=>'test-1',2=>'test-2'));
  $objForm->setLabel('Select Name');

  $objForm->addSelectField(2.2,array(1=>'test-1',2=>'test-2'),array('label'=>'Select Name'));

  $objForm->addCheckboxField(2.3);
  $objForm->addOptions(array(1=>'test-1'));
  $objForm->setLabel('Checkbox Name');

  $objForm->addCheckboxField(2.4,array(1=>'test-1',2=>'test-2'),array('label'=>'Checkbox Name'));</code></pre>
