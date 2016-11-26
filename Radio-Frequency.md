We are using radio frequency to communicate between the remote control and the collar so we have to learn something about the theory and practice of radio communication!

## General informations
La comunicazione radio più economica è quella a modulazione di ampiezza (AM), la stessa utilizzata per i controlli remoti dei cancelli automatici o delle automobili. 

### Interferenze
Il problema della comunicazione AM è che l'una esclude l'altra; se la si deve usare in ambiente urbano è bene evitare che la comunicazione sia continua. Piuttosto (proprio come fanno i telecomandi e gli altri dispositivi sopra citati) si deve preferire una comunicazione spot.

In Italia, una delle frequenze più utilizzate per questo tipo di applicazioni, che ricadono nella categora **libero uso**, è la **433.92 MHz**.

Per questo, i dispositivi indicati da _Tom Igoe_ (ripsttivamente [RF Link ricevitore](https://www.sparkfun.com/products/10535) e [RF Link trasmettitore](https://www.sparkfun.com/products/10532)) non possono essere usati o commercializzati in Italia.


### Portata

Per quanto concerne la portata invece bisogna che il dispositivo trasmettitore sia in grado di erogare una potenza sufficiente. 

Per raggiungere i **100 metri** di distanza ad esempio serve che il trasmettitore sia in grado di erogare almeno **50mW** di potenza (il modulo [TX433SAW](http://www.futurashop.it/modulo-tx-50-mw-8110-tx433saw) [[datasheet](http://www.futurashop.it/Allegato_PDF_IT/8110-TX433SAW.pdf)] della _Aurel_ e disponibile presso _Futura Elettronica_, è in grado di fornire tale potenza se alimentato a 12V (usando le [tipiche batterie](https://www.telecomandiuniversali.it/pila-duracell-alcalina-12-volt-23a-la-classica-batteria-per-telecomando.html) per telecomandi)).

### Codifiche
A questo punto ci si potrebbe chiedere, non si potrebbe usare un telecomando per cancelli esistente come trasmettitore e una sola scheda Arduino come ricevente. Programmandola opportunamente per adattarsi al telecomando?

Qui sorgono ulteriori questioni relative all'accoppiamento tra trasmettitore e ricevitore, alla codifica e decodifica del segnale.

* algoritmo [Keeloq](https://en.wikipedia.org/wiki/KeeLoq). Un'altra spiegazione [qui](http://www.futurashop.it/ricevitore-uscita-4-bit-con-hcs-8110-rx-4mhcs-4b?search=%208110-RX-4MHCS);
* **codice fisso** tramite l'uso del _dip switch_ ![dip switch](https://caravelli.files.wordpress.com/2014/04/dip-switchs-10.jpg);
* **codice dinamico** o **[rolling code](https://en.wikipedia.org/wiki/Rolling_code)** is a particular encryption system used to protect communication between radio transmitter and receivers, typically used for garage doors and keyless cars (nuova codifica **[Augmented Rolling Code](https://www.telecomandiuniversali.it/item/33-nuovi-telecomandi-con-codifica-arc-e-basi-dell-informatica-quotidiana-che-citiamo-tutti-i-giorni.html)** a 128bit).

## Various stuff
* [Federazione Italiana Aeromodellismo](http://www.fiamaero.it/radiocomando/radiocomando.htm)
* [articolo interessante sui telecomandi per cancelli](https://caravelli.wordpress.com/category/compatibilita/)
* [telecomandi universali](https://www.telecomandiuniversali.it/index.php?lang=it)

## What is a "SAW filter"?
[SAW fitler]()

## What "OOK" stands for?
[OOK](https://en.wikipedia.org/wiki/On-off_keying)

## What is the so called "supereterodina"?
[super eterodina]()

## Suppliers
* the italian [AUREL Spa](http://www.aurelwireless.com/), whose products are being sold also by **Futura Elettronica**; 