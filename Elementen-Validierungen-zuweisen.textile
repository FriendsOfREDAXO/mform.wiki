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
*** "Elementen Optionen zuweisen":https://github.com/joachimdoerr/mform/wiki/Elementen-Optionen-zuweisen
*** "+Elementen Validierungen zuweisen+":https://github.com/joachimdoerr/mform/wiki/Elementen-Validierungen-zuweisen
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

h1. Elementen Validierungen zuweisen

Mit MForm ist es möglich ohne Actions Input-Formulare mit Validierungen zu versehen. Dabei greift MForm auf ein geläufiges jQuery Plugin "Parsley":http://parsleyjs.org/documentation.html zurück. Die Validierungen lassen sich je nach Element als Attribut oder separiertes Übergabe-Array definieren.

h3. Übergabe-Array

Das Übergabe-Array für die Validierungen ist wie folgt aufgebaut:

<code> array('Validierungsbezeichnung_1', 'Validierungsbezeichnung_2') </code>

h6. Exemplarischer Aufruf für Email- und Empty-Validierung

<pre><code>  $objForm->addTextField(1);
  $objForm->setLabel('Label Name');
  $objForm->setAttributes(array('style'=>'width:200px'));
  $objForm->setValidations(array('compare','empty'));

  $objForm->addTextField(2);
  $objForm->setAttributes(array('label'=>'Label Name','validation'=>array('compare','empty')));

  $objForm->addTextField(3,array('label'=>'Label Name','style'=>'width:200px','validation'=>array('compare','empty')));</code></pre>

h6. Folgende Validierungen sind zulässig:

* <code>empty</code>
* <code>integer</code>
* <code>float</code>
* <code>alphanum</code>
* <code>dateIso</code>
* <code>compare</code> or <code>email</code>
* <code>minlength</code> *
* <code>maxlength</code> *
* <code>min</code> *
* <code>max</code> *
* <code>url</code>
* <code>regexp</code> *
* <code>data-mincheck</code> *
* <code>data-maxcheck</code> *

Die mit * gekennzeichneten Validierungen benötigen einen Verarbeitungswert. Die Validierungsbezeichnung wird hier als Array-Key genutzt. Im Array-Value wird dann der Verarbeitungswert erfasst.

<code> array('Validierungsbezeichnung'=>'Verarbeitungswert') </code>
