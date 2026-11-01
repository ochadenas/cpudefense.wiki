# Nota di versione

## Versione 1.65

Nuove funzionalità:
- Introdotti gli “Obiettivi” (32 finora)

Varie:
- Miglioramenti al processo di build (grazie a grimreaper)
- Pulizia del codice
- Versione target dell'SDK: 37


## Versione 1.64

Nuove funzionalità:
- Il pulsante « acquista più potenziamenti » è disponibile per tutti i tipi di chip (problema n.262).

Correzioni di bug:
- I requisiti degli eroi sono stati corretti, così Sid Meier è di nuovo disponibile (risolve il problema n.267).
- SHR e SHL avevano un effetto limitato oltre una certa potenza del chip (risolve il problema n.265).
- I chip ACC vengono ridisegnati al termine del tempo di ricarica (risolve il problema n.264).

Varie:
- Le posizioni dei pulsanti per vendita e acquisto multiplo per i potenziamenti dei chip sono state scambiate (risolve il problema n.263)
- Il pulsante « blocco scorrimento » è stato spostato nella parte superiore dello schermo.
- Il display a 7 segmenti ora ha un contorno profilato, che lo rende un po' più bello.


## Versione 1.63

Nuove funzionalità:
- Aggiunti pulsanti per acquistare più chip SUB o SHR contemporaneamente
- Nuovo blocco LED nella schermata di benvenuto

Correzioni di bug:
- Corrette le condizioni relative a Margaret Hamilton
- Corretto il layout della finestra di dialogo “Reimposta tutti gli eroi?”
- Risolto un altro piccolo errore nella schermata della banca di memoria

Varie:
- Nuovo colore dell’eroe per Sid Meier. Inoltre, alcune delle condizioni degli eroi sono state modificate e adattate alla descrizione presente nel wiki.

## Versione 1.62

Nuove funzionalità:
- Nuova eroina per la serie ENDLESS: Karen Spärck Jones. Questa eroina aumenta il numero di attaccanti che utilizzano lo stesso percorso, rendendo così più facile gestirli.

Correzioni di bug:
- Risolto un crash del gioco sui sistemi con versione Android inferiore a 15 (problema #354).

Varie:
- Traduzioni aggiornate.

## Versione 1.61

Nuove funzionalità:
- Una linea sottile simula un´immagine “bruciata” sul display del terminale.

Correzioni di bug:
- Risolti errori di layout, rimossa la barra del titolo
- Nella vista dei moduli di memoria, la riga più in alto poteva estendersi oltre il rettangolo.
- Le restrizioni di livello per eroi ed eroine non si applicano più alla serie Turbo. Risolve il problema n. 252.

Varie:
- Traduzioni aggiornate.

## Versione 1.60

Nuove funzionalità:
- I pulsanti Zoom in / Zoom out possono essere disabilitati nella finestra delle Impostazioni.
- La finestra „Informazioni“ è stata sostituita da una nuova attività „Extra“ che può essere sfogliata a sinistra e a destra e offre più spazio per elementi aggiuntivi.
- Un orologio a display a 7 segmenti è stato aggiunto all’attività „Extra“.
- È stata aggiunta una visualizzazione „Moduli di memoria“ per rappresentare le informazioni raccolte nel gioco. Questa è solo cosmetica e non ha alcuna funzionalità di gioco. Nota: Le informazioni vengono registrate solo a partire dalla versione 1.59.
- La sezione „Note di rilascio“ è stata rimossa. Al suo posto, l’app del browser viene avviata per mostrare le note di rilascio sul web.
- Il display a 7 segmenti ora include un punto decimale.
- Traduzione in cinese aggiunta (grazie a lalala_233).

Correzioni di bug:
- Lo scorrimento è stato reso meno fluido ma più reattivo.
- Risolto un bug che faceva sparire l’immagine della CPU dopo la perdita di una vita.

Varie:
- Il file di salvataggio obsoleto „prefs.xml.xml“ viene eliminato definitivamente.

## Versione 1.59

Nuove funzionalità:
- Il ridimensionamento della visualizzazione avviene tramite pulsanti anziché con il gesto di pizzicare.
- La selezione dei livelli scorre automaticamente fino alla fine dell´elenco.

Correzioni di bug:
- Ulteriori modifiche per la modalità "Edge-to-Edge"
- Risoluzione del problema #249 (si spera)
- Durante l´importazione della partita, il messaggio relativo alle diverse versioni era incomprensibile.

## Version 1.58

Nuove funzionalità:
- È possibile esportare e ripristinare la partita dalla finestra di dialogo "Impostazioni"
- La visualizzazione del gioco supporta la modalità "edge-to-edge" (schermo intero)

Correzioni di bug:
- Risolto un problema relativo allo scorrimento (issue #247)
- Corretta la visualizzazione dei chip MEM con diversi registri interni (issue #233)
- L'inserimento di chip aggiuntivi poteva causare un loop infinito durante la creazione di un livello

Varie:
- Il livello minimo dell'SDK è stato modificato da 21 a 23 (corrispondente ad Android 6)
- Inclusione di versioni più recenti di alcune librerie di sistema.


## Version 1.57

Nuove funzionalità:
- Nessuna.

Correzioni di bug:
- Ottimizzazione del codice disabilitata per evitare il crash dell'app

Varie:
- Utilizzo “target SDK” 36

## Version 1.56

Nuove funzionalità:
- È possibile ridimensionare la visualizzazione del gioco con il gesto di “pizzicare”.

Correzioni di bug:
- Corretti i tipi di chip disponibili e il numero di ondate per i livelli 22 e 32
- Reso più riconoscibile il contorno attorno ai chip MEM attivi (issue #233).
- Il layout grafico dei livelli tendeva a risultare piuttosto allungato sui dispositivi di grandi dimensioni.

Varie:
- Gli eroi in vacanze devono essere riselezionati ogni volta che si accede a un livello di congedo (issue #210).


## Version 1.55

Nuove funzionalità:
- Aggiunta la traduzione in italiano

Correzioni di bug:
nessuna

Varie:
- Aggiornamento dell'ambiente di compilazione, modernizzazione delle API
