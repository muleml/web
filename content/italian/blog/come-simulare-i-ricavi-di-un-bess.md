---
date: "2026-11-30"
title: "Come simulare i ricavi di un BESS: il caso italiano (prima parte)"
image: "images/blog/ricavi-bess/copertina.png"
author: "francesco-falcolini"
draft: false
translationKey: "bess-revenue-simulation"
---

In muleML siamo partiti dalla fisica dei materiali e dall’elettrochimica delle batterie. I nostri primi modelli nascevano da domande su ciò che accade dentro le celle. Come stimare lo stato di carica? Quanta energia è ancora utilizzabile? Come varia la capacità della batteria con l’uso e con il tempo?

Ma quando si passa dalla cella a un BESS che opera sul mercato, il problema cambia. 
L'obiettivo principale diventa rispondere a questa domanda:

> Quale strategia di partecipazione ai mercati offre il miglior margine atteso, tenendo conto dei vincoli fisici dell’impianto, del degrado e dell’incertezza su prezzi e attivazioni?

Per affrontare questo problema abbiamo dovuto estendere i nostri modelli a ciò che accade _attorno_ alla batteria. I prezzi, le scadenze di mercato, gli impegni contrattuali e le richieste del gestore della rete incidono sul modo in cui l’impianto viene utilizzato. Abbiamo dovuto, soprattutto, simulare le decisioni commerciali prese in momenti diversi, quando cambiano le informazioni disponibili e le opportunità di ricavo.

In questo articolo vedremo come impostare un modello per il caso italiano, il cui quadro regolatorio è definito dal Testo Integrato del Dispacciamento Elettrico (TIDE), dal Codice di Rete di Terna e dalle regole del mercato elettrico gestito dal GME. Ci concentreremo sull’arbitraggio energetico e sui servizi di riserva e bilanciamento, senza affrontare i meccanismi di remunerazione della capacità e gli altri strumenti contrattuali di lungo periodo.

Sebbene la trattazione si concentri sul mercato italiano, la metodologia proposta è adattabile anche ad altri mercati elettrici.

## Il mercato italiano dal punto di vista del modello

Prendiamo come riferimento un BESS da 10 MW e 40 MWh. Assumiamo che l’impianto possa erogare tutta la sua potenza nominale, ricordando che in un impianto reale la potenza e l’energia disponibili dipendono anche dallo stato e dalle condizioni operative delle batterie.

Seguiamolo in una giornata di mercato. Per semplicità espositiva consideriamo un intervallo di un’ora, pur tenendo presente che il mercato italiano prevede anche prodotti e programmi su base quartoraria.

Per capire cosa potrà fare il BESS tra le 18 e le 19, dobbiamo ricostruire le decisioni prese prima di quell’ora. A ogni passaggio cambiano le informazioni disponibili e gli impegni che l’impianto deve rispettare.

{{< single-image
  src="images/blog/ricavi-bess/mercati-bess.png"
  alt="Domini temporali delle decisioni e delle attivazioni nei mercati rilevanti per un BESS"
  class="img-fluid rounded-lg d-block mx-auto"
  width="1600x"
>}}

**Il giorno prima si definisce la posizione iniziale.** Sul Mercato del Giorno Prima (MGP) l’operatore presenta offerte sulla base delle previsioni di prezzo e dello stato di carica atteso. Solo con l’esito dell’asta conosce prezzi e quantità accettate. Supponiamo che l’esito porti a programmare un’immissione di 8 MW tra le 18 e le 19. Da quel momento, lo scambio concluso entra nel bilancio economico e il programma di immissione diventa il riferimento per le decisioni successive.

**Avvicinandosi alla consegna, la posizione può cambiare.** Sul Mercato Infragiornaliero (MI), l’operatore può ridurre l’immissione prevista comprando parte dell’energia già venduta, per esempio se il BESS ha meno energia disponibile del previsto. Allo stesso tempo, se ha già assunto un impegno di riserva, ogni modifica al programma deve preservare la potenza e l’energia necessarie per rispettarlo. Le sessioni dell’infragiornaliero e i processi di approvvigionamento dei servizi si intrecciano. Per questo il modello deve seguire le scadenze dei singoli prodotti.

**Per i servizi di rete, l’impegno e l’attivazione arrivano in momenti diversi.** Nel caso italiano, Terna approvvigiona le risorse necessarie al bilanciamento e al ridispacciamento attraverso il Mercato per il Bilanciamento e il Ridispacciamento (MBR) e specifici meccanismi di approvvigionamento della riserva. Supponiamo ora che il BESS si impegni a mantenere disponibili anche 2 MW di riserva a salire. Questa disponibilità deve essere considerata già nella pianificazione, anche se non sappiamo ancora quando e in quale misura verrà richiesta l’attivazione. L’energia effettivamente movimentata si conosce durante la consegna. Per la FCR (Frequency Containment Reserve) dipende dalla frequenza misurata localmente, per l’aFRR (automatic Frequency Restoration Reserve) dal segnale di regolazione e per la mFRR (manual Frequency Restoration Reserve) dall’ordine di attivazione. Il modello deve quindi rappresentare separatamente la potenza impegnata come riserva e l’energia effettivamente movimentata, applicando le specifiche regole di remunerazione previste per ciascun servizio e meccanismo di approvvigionamento.

{{< single-image
  src="images/blog/ricavi-bess/frequenza-riserve.png"
  alt="Andamento della frequenza e intervento delle riserve FCR, aFRR e mFRR"
  class="img-fluid rounded-lg d-block mx-auto"
  width="1600x"
>}}

**Dopo la consegna si chiudono i conti.** Il _settlement_ valorizza gli scambi e i servizi e regola eventuali sbilanciamenti. Se il BESS modifica l’immissione programmata in risposta all’attivazione di un servizio, il modello deve distinguere l’energia attribuita al servizio dagli eventuali scostamenti residui. Il settlement deve tenere conto delle specifiche regole di valorizzazione e delle responsabilità dei soggetti che operano sul mercato.

Per simulare questa giornata, dunque, **ogni informazione deve entrare nel modello nel momento in cui diventa disponibile**. Il prezzo noto dopo l’asta serve a calcolare l’esito di un’offerta. La decisione di presentarla si prende prima, sulla base delle previsioni.

## Chi opera sul mercato e a chi serve il modello?

Quando diciamo che «il BESS vende energia» o «offre riserva», dietro quelle decisioni possono esserci soggetti diversi. Vediamo di chi si tratta:

- Il **BRP** (_Balance Responsible Party_) è responsabile dei programmi delle unità che gestisce e risponde economicamente degli sbilanciamenti che gli sono attribuiti. Può usare il modello per capire quando conviene correggere una posizione sull’infragiornaliero e quanto rischia se lo scostamento rimane fino alla consegna.
- Il **BSP** (_Balancing Service Provider_) presenta le offerte per i servizi a cui l’impianto è abilitato e risponde verso Terna degli impegni assunti. Nel nostro esempio, può usare il modello per verificare se conviene offrire i 2 MW di riserva a salire e se lo stato di carica previsto consente di erogarli per tutta la durata richiesta.
- Il **trader** cura la strategia commerciale. Può coincidere con il BRP oppure operare sui mercati dell’energia per sua delega. Usa il modello per decidere quali offerte presentare e come aggiornare la posizione quando cambiano le previsioni.

Per il **proprietario o lo sviluppatore**, la simulazione serve anche prima che l’impianto entri in esercizio. Permette di confrontare diversi _revenue stack_ e di valutare le proposte degli operatori commerciali. Lo stesso BESS può generare lo stesso margine sui mercati, ma lasciare al proprietario importi diversi a seconda di come il contratto ripartisce ricavi, commissioni e costi di sbilanciamento.

## Il problema del revenue stacking

Puntare su una sola fonte di ricavo può mettere a rischio la sostenibilità economica di un BESS. Per ridurre questa dipendenza si ricorre al **revenue stacking**, cioè alla combinazione di più fonti di ricavo per lo stesso BESS. Affiancare all’arbitraggio i servizi di riserva, per esempio, permette di valorizzare l’impianto anche quando la compravendita di energia offre margini ridotti o impegna soltanto una parte della potenza disponibile.

È proprio qui che emerge la difficoltà del problema. 
Per stimare quanto si può guadagnare combinando arbitraggio e riserva, sembrerebbe naturale valutare le due attività separatamente e sommare i risultati. In questo modo, però, ciascun calcolo considera l’intera batteria a propria disposizione, senza tenere conto degli impegni derivanti dalle altre attività.

Supponiamo che, tra le 18 e le 19, il modello di arbitraggio programmi di immettere in rete tutti i 10 MW. Per la stessa ora, il modello dedicato alla riserva prevede di offrire 10 MW a salire. Che cosa accadrebbe se Terna chiedesse la piena attivazione? L’impianto dovrebbe erogare i 10 MW già programmati **più altri 10 MW**. Sommando i due risultati economici avremmo attribuito al BESS i ricavi di due impegni che non può onorare insieme.

Una combinazione realizzabile potrebbe essere, come già ipotizzato in precedenza, programmare una vendita a **8 MW** e tenere disponibili **2 MW di riserva a salire**. Occorre anche verificare che lo stato di carica consenta di sostenere il programma di vendita e l’eventuale attivazione per la durata richiesta.

A quel punto possiamo sommare i ricavi delle operazioni compatibili. Per capire **quanto valore aggiunge la riserva**, confrontiamo il margine di questa strategia con quello che lo stesso BESS avrebbe ottenuto dedicandosi al solo arbitraggio. La differenza tiene conto sia di quanto guadagniamo offrendo riserva sia del margine a cui rinunciamo per tenere liberi quei 2 MW: quest’ultimo rappresenta il **costo opportunità** della riserva.

La compatibilità fisica, tuttavia, non è sufficiente. Occorre verificare anche che la combinazione delle diverse attività sia consentita dalle regole di mercato e dagli impegni contrattuali assunti dall’operatore.

## Come funziona la simulazione

La **simulazione** riproduce l’intera sequenza delle decisioni di mercato e delle loro conseguenze. A ogni passaggio, l’**ottimizzazione** sceglie che cosa fare con le informazioni disponibili. L’**esecuzione simulata** fa avanzare il tempo e ricostruisce gli effetti delle decisioni sulla batteria e sul risultato economico.

Riprendiamo il nostro BESS da 10 MW. Tra le 18 e le 19 ha in programma di immetterne 8. Finché le relative finestre di mercato sono aperte, può destinare i 2 MW rimanenti a una vendita aggiuntiva oppure offrirli come riserva a salire. L’ottimizzatore confronta le opzioni compatibili con lo stato di carica previsto e gli impegni già presi. Nel calcolo del margine atteso tiene conto anche del **costo del degrado**. Una vendita può generare più ricavi e lasciare un margine inferiore se il costo dell’usura aggiuntiva supera il ricavo in più. 

Nell’esecuzione simulata, prezzi, esiti delle offerte e attivazioni entrano nel modello man mano che diventano disponibili. Se i 2 MW di riserva vengono attivati per mezz’ora, l’impianto passa da 8 a 10 MW e immette in rete **1 MWh in più**. Il modello calcola il margine ottenuto nello scenario, aggiorna lo stato di carica tenendo conto delle perdite e stima il degrado associato al profilo di esercizio. Nel tempo, il degrado può ridurre l’energia utilizzabile e la potenza disponibile, limitando le offerte che il BESS potrà sostenere.

Possiamo far avanzare il simulatore con un’**ottimizzazione a orizzonte mobile**. A ogni nuova finestra decisionale, l’ottimizzatore riparte dallo stato aggiornato del BESS, incorpora le nuove previsioni e sposta in avanti il periodo di pianificazione. Ricalcola così le decisioni ancora aperte, nel rispetto degli impegni già assunti.

{{< single-image
  src="images/blog/ricavi-bess/simulazione.png"
  alt="Schema della simulazione: ottimizzazione, esecuzione simulata, stato aggiornato ed esito economico"
  class="img-fluid rounded-lg d-block mx-auto"
  width="1600x"
>}}

## Nella seconda parte

Avevamo pensato di cavarcela con un solo articolo. Poi ci siamo resi conto che la complessità meritava un approccio più graduale e abbiamo deciso di dividere la trattazione in due parti.

Nella seconda parte costruiremo il simulatore fase per fase, dai dati di ingresso alle decisioni di mercato. Partiremo da un esempio numerico con una semplice stima della probabilità di attivazione, per poi affrontare il problema dell’incertezza in modo più articolato.

Estenderemo infine la simulazione a un anno per capire, a parità di condizioni di mercato, quanto margine aggiunge la riserva all’arbitraggio, quali rischi comporta e come incide sul degrado della batteria.

## Riferimenti

- [ARERA – Testo Integrato del Dispacciamento Elettrico (TIDE)](https://www.arera.it/area-operatori/produzione-tide) – Quadro regolatorio del dispacciamento elettrico italiano.
- [Terna – Codice di Rete](https://www.terna.it/it/sistema-elettrico/codici-rete) – Regole tecniche e operative per il dispacciamento, l’abilitazione e la partecipazione ai servizi di rete.
- [GME – Gestore dei Mercati Energetici](https://www.mercatoelettrico.org/) – Disciplina del mercato elettrico, regole di negoziazione e funzionamento dei mercati dell’energia.
- [muleML – Perché l’incertezza conta: il vero valore delle previsioni](https://www.muleml.com/blog/incertezze-previsioni/) – Approfondimento sul ruolo dell’incertezza nei processi decisionali e di ottimizzazione.

*Il quadro regolatorio descritto nell’articolo fa riferimento alle disposizioni applicabili a novembre 2026. Gli esempi numerici hanno finalità illustrative.*