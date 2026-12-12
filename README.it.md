# Asciugatrice Bosch Serie 4 su ESPHome (D-Bus)

🇬🇧 [English version](README.md)

Come leggere lo stato di un'asciugatrice **Bosch Serie 4 WTW85478II/11** (tipo WDT67, 7 kg, pompa di calore) direttamente dal suo bus interno (**D-Bus**), senza cloud e senza Home Connect, con una scheda ESP32 e **ESPHome**. I dati vengono poi usati da un Raspberry Pi che gestisce i consumi di casa.

Questo repository raccoglie quello che ho imparato: la configurazione ESPHome e la **tabella dei messaggi D-Bus** decodificati su questo modello. Spero sia utile a chi vuole fare una cosa simile.

## Ringraziamenti

Questo lavoro esiste solo grazie a due progetti:

- **[Bouni](https://github.com/Bouni)** e la sua scheda **[BSH-Board](https://github.com/Bouni/BSH-Board)**: ESP32-C6 già pronta, con connettore RAST, che si collega al D-Bus senza saldare niente. Grazie Bouni!
- **[hn/bsh-home-appliances](https://github.com/hn/bsh-home-appliances)**: lo studio del protocollo D-Bus degli elettrodomestici B/S/H e il componente ESPHome `bshdbus` usato qui.

## Hardware

| Parte | Dettaglio |
| --- | --- |
| Asciugatrice | Bosch Serie 4 WTW85478II/11, tipo WDT67, 7 kg |
| Scheda | BSH-Board di Bouni (ESP32-C6), sul connettore D-Bus della scheda comandi |
| Alimentazione | dal D-Bus: con la manopola su **Spento** anche l'ESP è spento |
| Presa | Shelly per misurare i watt e togliere corrente a fine ciclo |

⚠️ Si lavora dentro un elettrodomestico collegato alla rete a 230 V: staccare sempre la spina prima di aprire. Lo fai a tuo rischio.

## Software

- `esphome/asciugatrice.yaml`: la configurazione completa. Password e chiavi sono in `secrets.yaml`, non pubblicato; vedi `esphome/secrets.example.yaml`.
- D-Bus a **9600 baud**: RX su GPIO4, TX su GPIO5, LED di attività su GPIO7.
- A ogni messaggio ricevuto il registro di ESPHome stampa `dest`, `cmd` e i byte: è il modo più semplice per scoprire nuovi codici.

## Messaggi D-Bus decodificati

Ricavati confrontando il registro di ESPHome con quello che faceva l'asciugatrice (programmi, porta, pause, avvio posticipato, guasti provocati apposta). I valori sono quelli osservati su **questo modello**: su altri modelli possono essere diversi.

### `dest 0x21`, `cmd 0x1000`: stato (byte 0) e porta (byte 1)

| Byte 0 | Stato |
| --- | --- |
| 2 | Dopo fine ciclo |
| 20 | Spenta |
| 22 | In funzione |
| 23 | Fine ciclo |
| 46 | Avvio accettato |

Byte 1: **3** = porta aperta, **6** = porta chiusa.

Due valori **non sono stati veri** e nella configurazione vengono ignorati (verificato nei registri dall'11/12/2026):

- **12**: arriva circa 30 secondi dopo ogni altro valore, in qualunque stato, anche ad asciugatrice in funzione;
- **41**: arriva solo quando si apre o si chiude la porta, insieme al byte 1 della porta.

- **48**: arriva dopo un **calo di corrente** (anche brevissimo) e all'accensione: il programma è perso e riparte da capo (verificato il 12/12/2026 staccando la spina durante un ciclo).

Altri valori visti ma non ancora capiti: 15 e 32.

### `dest 0x11`, `cmd 0x1001`: avvio (byte 0)

| Valore | Significato |
| --- | --- |
| 1 | In funzione |
| 3 | Pronta all'avvio |
| 4 | Pannello in standby: arriva 5 minuti dopo l'ultima attività, **anche senza nessun ciclo**. Non è la fine del ciclo. |
| 35 | Avviata |
| 36 | Avvio accettato (anche durante l'avvio posticipato) |
| 37 | Spenta |
| 46 | Arriva un secondo prima del 4 (significato da confermare) |

### `dest 0x21`, `cmd 0x1002`: tempo residuo

Byte 0 e 1 = secondi (alto, basso). Diviso per 60 = minuti. Durante l'avvio posticipato indica la **durata del programma**, non l'ora di fine. Prima della fase "Armadio raggiunto" è solo una stima.

### `dest 0x21`, `cmd 0x1003`: fase (byte 0)

| Valore | Fase |
| --- | --- |
| 5 | Finito |
| 7 | Fine antipiega |
| 9 | Scambiatore sciacquato |
| 10 | Avvio |
| 11 | Asciugatura |
| 12 | Stiro raggiunto |
| 13 | Armadio raggiunto |
| 14 | Arriva nello stesso secondo di "Finito" (significato da confermare) |

### `dest 0x21`, `cmd 0x1007`: guasto (byte 1)

| Valore | Guasto |
| --- | --- |
| 0 | Nessuno |
| 1 | Filtro pelucchi / scambiatore da pulire |
| 3 | Vasca dell'acqua piena |

Il guasto arriva **qualche secondo dopo** la fase "Finito": conviene aspettare una decina di secondi prima di decidere se il ciclo è finito bene.

### `dest 0x11`, `cmd 0x1006`: programma (byte 0) e opzioni

| Valore | Programma |
| --- | --- |
| 1 | Cotone extra asciutto |
| 2 | Cotone normale |
| 3 | Cotone stiratura |
| 4 | Sport/Fitness |
| 5 | Asciugamani |
| 6 | Mix |
| 10 | Lana finish |
| 11 | Rapido 40 min |
| 12 | Camicie |
| 13 | Sintetici stiratura |
| 14 | Sintetici normale |
| 15 | Sintetici extra asciutto |
| 17 | Piumini |
| 18 | Tempo caldo |
| 19 | Tempo freddo |

Opzioni nello stesso messaggio: **byte 1** = durata dell'antipiega in minuti; **byte 3** × 100 = giri della centrifuga impostati; **(byte 4 − 6) / 2** = livello di asciugatura.

Questi risultati coincidono con quelli trovati da un altro utente su un'asciugatrice Constructa simile (scheda EPT58131): [discussione #148 di hn/bsh-home-appliances](https://github.com/hn/bsh-home-appliances/discussions/148).

## Cosa ho imparato (utile per l'automazione)

- **Avvio posticipato**: l'asciugatrice resta in "Avvio accettato" anche per ore. Se un automatismo le toglie corrente in quel momento, il programma si ferma: serve leggere lo stato dall'ESP prima di spegnere.
- **Fine ciclo**: va letta dalla Fase (5 o 7), non dall'Avvio 4, che è solo lo standby del pannello.
- **Antipiega** ("Stira meno"): dopo "Finito" il cestello continua a girare a intervalli, con Avvio ancora "In funzione", fino a 150 minuti. Il bus non lo segnala in modo diretto.
- **Pausa o calo di corrente**: aprire la porta durante il ciclo e un breve calo di corrente riportano entrambi l'Avvio a 3 "Pronta all'avvio". Dopo un calo arriva anche lo Stato **48** e il tempo residuo torna quello del programma intero: il ciclo riparte da zero. Con la porta il programma resta.
- **Avvio e ripresa** mandano la stessa sequenza su `0x11/0x1001`: 35 (`23 00`) → 36 (`24 00`) → 1 (`01 00`) "In funzione". L'invio di un comando di avvio dall'ESP non è ancora stato provato.
- **Riasciugatura**: a volte dopo l'antipiega torna in fase "Asciugatura" (biancheria ancora umida). Un ciclo è arrivato a durare 8 ore: la causa probabile è il filtro dello scambiatore sporco.
- **Porta aperta** a ciclo in corso: il ciclo va fatto ripartire a mano.
- Alla riconnessione l'ESP rimanda tutti i valori insieme: per capire cosa è successo prima e cosa dopo serve un piccolo margine di tempo (2 secondi).

## Come lo uso

Un Raspberry Pi 4 si collega all'ESP con l'API nativa di ESPHome (libreria Python `aioesphomeapi`) e:

- non spegne mai l'asciugatrice durante un avvio posticipato o una pausa;
- manda un messaggio Telegram a inizio antipiega e a fine ciclo, con durata, kWh e costo, oppure "terminato con anomalie" e l'azione da fare (pulire il filtro, svuotare la vasca);
- toglie corrente con lo Shelly 5 minuti dopo un fine ciclo senza anomalie;
- con un'anomalia la lascia accesa, così il display mostra l'allarme.

## Licenza

[MIT](LICENSE) per i file di questo repository. Il componente ESPHome e la scheda restano dei rispettivi autori, con le loro licenze.
