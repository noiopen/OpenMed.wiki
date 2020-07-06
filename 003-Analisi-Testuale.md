questa sezione contiene l'analisi testuale della procedura.
lo scopo dell'analisi testuale è l'individuazione delle entità che agiscono in questa applicazione e la descrizione dei processi che le coinvolge.

# Entità

## utenti

gli **utenti** sono gli utilizzatori della applicazione, si specializzano in **assistiti**, **terapeuti** e **volontari**

## Assistiti

gli **assistiti** sono i soggetti che utilizzano la app per trovare** ambulatori**, **terapeuti** e per seguire le cure

gli **assistiti** sono **utenti**

## Terapeuti

i **terapeuti** sono i soggetti che possono erogare **trattamenti sanitari** agli **assistiti**

i **terapeuti** sono **utenti**


## Volontari

i **volontari** sono i soggetti che mettono a disposizione il proprio tempo per aiutare gli **assistiti**

i **volontari** sono **utenti**

## Trattamenti Sanitari

i **trattamenti sanitari** sono prestazioni che possono essere erogate a favore degli **assistiti**

## Ambulatori

gli **ambulatori** sono le istituzioni presso le quali gli **assistiti** possono ricevere **trattamenti sanitari**

## Appuntamenti

gli appuntamenti sono una relazione tra gli **assistiti** e i **terapeuti**, oppure tra gli **assistiti** e i **volontari** 

a queste relazioni sono associate le proprietà

* data_prenotazione
* data_erogazione
* stato
