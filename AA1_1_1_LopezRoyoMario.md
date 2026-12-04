# AA1_1_1_LópezRoyoMario

## A. Computadors

### 1. Per què la GPU té més facilitat per a renderitzar gràfics que la CPU?

La CPU té més facilitats perquè està dissenyada per gestionar operacions generals i complexes, amb pocs nuclis però més eficients. En canvi, la GPU té molts més nuclis (però menys potents) que serveixen per dividir tasques més grans i repetitives en operacions petites que es poden executar alhora.

### 2. Instal·la el paquet fastfetch a una màquina virtual i mostra una captura de pantalla amb un exemple d’ús. Indica 2 fitxers que utilitza el paquet per consultar informació de l’ordinador.

<img width="637" height="279" alt="Screenshot 2026-12-04 204350" src="https://github.com/user-attachments/assets/31bdf8dc-c747-498c-b90a-0a8d825f5229" />

Fitxer 1 (/etc/os-release): Mostra el nom i la versió del sistema operatiu.

Fitxer 2 (/proc/cpuinfo): Mostra la informació del processador.



## B. Sistemes operatius

### Per què els sistemes operatius més utilitzats en servidors, consoles i dispositius incrustats estan basats en sistemes operatius de codi obert?

Perquè són gratuïts, també com són de codi obert ho poden modificar i treure tot el que no vulguin per a adaptar-se exactament al que els sigui necessari. Finalment també perquè és molt més segur.

### Busca a distrowatch una distribució que et cridi l’atenció. Explica alguna de les seves característiques i mostra alguna captura.

CapivaraOS té tres edicions d'escriptori: Marsh amb 'KDE Plasma', Snout amb 'Gnome(utilitzada també per Ubuntu)' i Pup amb 'Xfce (utilitzada també per Xubuntu)' i una variant per a servidor domèstic 'HERD'.
<img width="640" height="400" alt="image" src="https://github.com/user-attachments/assets/9518b25d-95a5-4a37-a42f-2ae903d11e96" />



## C. Llicències de programari

### Busca el repositori oficial d’un programa de codi obert i completa:

#### Mostra el programa i l’enllaç al seu repositori.
<img width="480" height="392" alt="image" src="https://github.com/user-attachments/assets/9e3797a9-8ec7-4ea9-97c9-02bf0c5a5199" />

https://www.blender.org/

#### Quina llicència utilitza i en què consisteix.

Utilitza la llicència GPLv3. Basicament, es una llicència de codi obert amb copyleft. que permet utilitzar, modificar i distribuir el programa lliurement. Però totes les versions modificades que es distribueixin han de mantenir la mateixa llibertat amb el codi font tenint la mateixa llicència.

#### Podries modificar el seu codi font? Per què?
Sí, perquè el seu codi font és públic i la seva llicència ho permet.

#### Explica quina diferència hi hauria si aquest programa fos propietari.

Si fos programari propietari, no hi hauria accés lliure al codi font per veure com funciona i modificar-lo. També hi hauria llicències comercials amb les seves condicions i molt probablement una subscripció de pagament.

#### Quins punts engloba la filosofia del free software que hem vist a classe?

Llibertat 0: Executar el programa com es vulgui.

Llibertat 1: Analitzar com funciona el programa i modificar-lo perquè faci el que es vulgui, modificant el codi font.

Llibertat 2: Redistribuir còpies per ajudar a altres.

Llibertat 3: Distribuir còpies de les versions modificades a tercers.


## D. Comandes Bash

### Fes un script amb “nano” anomenat “text2coloredascii.sh” i completa’l amb les següents instruccions:

* Es dona la benvinguda a l’usuari utilitzant les comandes echo i whoami.
* Es llegeix el contingut del fitxer “missatge.txt” i es mostra per pantalla utilitzant la comanda figlet i lolcat.


## Bibliografia:
https://aws.amazon.com/es/compare/the-difference-between-gpus-cpus/

https://distrowatch.com/table.php?distribution=capivaraos

https://docs.blender.org/manual/es/2.91/getting_started/about/license.html

https://docs.blender.org/manual/es/2.91/getting_started/about/license.html
