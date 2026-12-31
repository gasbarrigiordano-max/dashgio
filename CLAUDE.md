# Dashboard di Giordano (dashgio)

## Regola fissa: pubblicare sempre in automatico

Ogni volta che l'utente chiede una modifica, senza aspettare altre conferme:

1. Fai la modifica, commit e push sul branch di lavoro.
2. Apri tu la pull request verso `main`.
3. Uniscila subito con il merge normale ("merge", non "squash"), così il sito (GitHub Pages da `main`) si aggiorna da solo.
4. Alla fine dai all'utente il link della pull request.

L'utente l'ha chiesto espressamente: non deve aprire né unire nulla a mano.

## Versione (a ogni pubblicazione)

Cambia la versione in **due posti uguali**: `versione.json` (`{"v":"AAAA-MM-GGx"}`) e `const VERSIONE` in `index.html`.
La Dashboard la controlla: se sul sito ce n'è una diversa si ricarica da sola, e le app nelle cornici si aprono con
`?v=versione`. Senza questo, sull'iPhone (Dashboard aperta dalla schermata Home) restano le pagine vecchie in memoria.

## App

Icona (Dashboard, Palestra, Lavoro, Locali): "Riquadri delle app" (G arancione, grafico, anello, andamento su fondo scuro):
`dashboard-512.png`, `dashboard-180.png` (iPhone/Mac, apple-touch-icon), `dashboard-favicon.png` (64); nei link `?v=2` perché
l'iPhone non tenga quella vecchia. Il Bilancio ha le sue (`bilancio/icona-*.png`).

Vedi README.md. `locali/` è la dashboard da PR (prima nel repo dashboard-locali, ora integrata qui):
tavoli per serata e percentuale calcolata da sola, dati in `bilancio/{uid}/locali/locali`.
Percentuali: Room 26 15%, In Space 20% (HYN sul sito Elite), Grotta Aurelia 15%, Sunbay 15%, Nice 15% (da confermare; logo
`loghi/nice.png` dal suo listino). Zona Calda non è un
locale ma un'organizzazione: niente tavoli e tutto diviso per serata. `serate` (id, nome, data) e `spese` (data, importo,
descrizione, categoria, serata = id o "" per le spese generali, nota, pagata) nella stessa voce; riepiloghi per serata
(Tutte le serate: confronto tra serate e categorie; una serata: totale, da pagare, per categoria, elenco).
Spese fisse (`fisse`: desc, cat, importo, nota) = modello uguale per ogni serata (affitto, luci, service…): entrano da sole
nelle serate nuove (e con "Aggiungile" in quelle già create) come spese con `tipo:"fissa"` e `fissa` = id del modello; le altre
(bar, DJ, SIAE, sicurezza…) sono `tipo:"variabile"`, inserite serata per serata. Riepiloghi fisse/variabili per serata e in totale.
Le spese non chiedono la data: prendono quella della serata. In "Tutte le serate" il riquadro "Spese di tutte le serate" (e il
pulsante in alto) aggiunge una spesa di tutte le serate = spesa fissa, senza data, messa anche nelle serate da fare già create.
Checklist della serata: modello uguale per tutte (`check`: id, testo, quando prima/giorno/dopo; se manca vale CHECK_BASE
in locali/index.html), spunte e voci per serata in `serate[].fatti`, `extra` (solo quella serata), `tolte` (voci del modello
tolte solo lì). Sezione "Checklist" in Zona Calda per cambiare il modello.
Spese di Zona Calda: `chi` = chi l'ha anticipata (Giordano o David, `ZC_SOCI`; la spesa diventa pagata). A fine serata si fanno i conti:
`ripresa: true` = soldi già presi dall'incasso (pulsante "Anticipata" → "Pagata" sulla spesa, o "Pagato tutto a X" nel riquadro
"Conti della serata", che mostra per ognuno anticipato, già pagato e da prendere, e il totale da prendere dall'incasso).
Tutte le spese (fisse, variabili, anticipate): toccando "Da pagare" o "Anticipata" si sceglie Bonifico o Contanti (`come`) e diventa
pagata (l'anticipata anche ripresa); anche nel modulo ("Cash o bonifico"); riepilogo "Stato" diviso così. Accanto allo stato
c'è l'etichetta Cash/Bonifico (`come`: "contanti"|"bonifico"), che si sceglie anche da pagare toccandola; con il modo già scelto
"Da pagare" segna pagata subito senza chiedere. Accanto al totale di fisse e variabili (e nel riquadro "Da pagare") quanto resta da
pagare con bonifico, cash e da scegliere (`daPagareCome`). Le cifre dei riquadri non vanno mai a capo: si rimpiccioliscono
(container query, `--n` = caratteri); importi sempre col punto delle migliaia. Ridisegnando la stessa schermata (stesso locale e serata, dopo
Pagata/Cash/Bonifico/Salva) la pagina resta dov'era (`disegna` tiene la posizione e l'altezza durante il ridisegno).
Incassi di Zona Calda (`incassi`: serata, cent, metodo "pos"|"cash", cat, nota): dentro la serata pulsante "Aggiungi incasso",
riquadri Incassi (POS/Cash) e Utile (incassi − spese), elenco prima delle spese; nei Conti il cash che resta dopo gli anticipi.
In "Tutte le serate": incassi e utile totali e "Incassi per serata". Dentro una serata c'è anche il "+" tondo fisso in basso a
destra (`#fab-spesa`, resta lì scorrendo) che aggiunge una spesa a quella serata. In "Tutte le serate"
accanto a "Spesa di tutte le serate" c'è "Spesa per la prossima serata" (serata già scelta).
Capodanno (scelta "🥂 Capodanno" in Zona Calda, `zcSel="capodanno"`; dati `capodanno` nella stessa voce = `CAP`): formule con
prezzi presi dalla pagina capodanno del sito (`CAP_BASE`: gala Red Carpet 149, Gold 139, buffet con tavolo 99, buffet 69, dolci 39,
ingresso tavolo 90, tavolo 10/12 1.000, ingresso 29, camere 180/230, navetta 30; "Cambia prezzi") e prenotazioni (nome, tel,
`righe` = {formula: quantità}, acconto + metodo (`metodoSaldo`; metodi Cash, POS, Bonifico, `CAP_METODI`), `saldata`, nota). Riquadri: prenotazioni e persone,
totale prenotato, incassato (POS/Cash/Bonifico), da incassare, persone prenotate (tutti gli ingressi: ogni ticket a persona = 1,
cene, dolci e ingressi compresi; tavolo 10/12 = 10, `CAP_TAVOLO_PERSONE`; camere e navetta 0; `postiDi`), con il dettaglio per formula; riepilogo per formula. Niente percentuale di guadagno: a Capodanno si ragiona sui ticket venduti. Ogni prenotazione è di Giordano o di David (`chi`, campo "Di chi"; `ZC_SOCI`): riepilogo "Giordano e David · senza navetta" (persone, prenotazioni, navetta, incassato), filtri sopra l'elenco (Tutte · Giordano · David · Senza nome, `capChi`; la prenotazione nuova prende quello del filtro) con il totale del filtro, e riquadro "Totale senza navetta" (diviso tra i due). Il totale è diviso in cene (e ingressi), navetta e camere (`partiPren`): nel riquadro Totale prenotato, sotto il titolo Prenotazioni ("Totale cene · Totale navetta") e sulla prenotazione che ha navetta o camere. Ordine dell'elenco (`capOrd`, ricordato in `localStorage loc:capOrd`): Dalla prima (predefinito) · Dall'ultima · A–Z; il momento
in cui è stata segnata viene dall'id (`quandoPren`: t + Date.now in base 36), se no l'ordine di inserimento; sulla riga "prenotata il …". Niente riquadro "Spese e incassi della sera" (tolto).
Zona Calda è anche l'altro progetto: il sito zonacaldaclubuse.it (repo `sito-zonacalda`: lista, inviti, porta, staff,
backstage, regia, Foglio Google). Nella sezione ci sono i link alle sue pagine. Le serate si creano dall'app ("+ Serata");
`ZC_SERATE` (locali/index.html) ha quelle di partenza (28 novembre). Loghi in `locali/loghi/` con i colori originali (non adattati come sul sito Elite); Sunbay ancora da avere.
Listini dei locali: pulsante "Listino" in Locali → finestra con i listini (immagini in `locali/listini/`, elenco `LISTINI` in
locali/index.html: Room 26 distillati e champagne, Nice). Si apre su quello del
locale in vista; toccando l'immagine si ingrandisce. Per aggiungerne uno: immagine webp in `locali/listini/` e una riga in `LISTINI`.
Ordine dei locali: pulsante "Ordina" nella Panoramica di Locali (frecce su/giù, `dlg-ordina`): l'ordine è quello di `locali`
nella voce salvata e vale nella barra e nelle schede (`applica` riordina `VENUES`; i locali nuovi vanno in fondo).
Le percentuali si cambiano: per locale (bottone della percentuale sulle schede della Panoramica, o matita del locale;
vale per i tavoli nuovi) e tavolo per tavolo (campo Percentuale nel modulo del tavolo).

Bilancio › nuova spesa: "Pagato a rate" propone la prima rata il giorno dell'acquisto (segue la data finché non la cambi; la rata di
quel giorno esce subito). "Acquisto di gruppo" ha "Divisa in (persone)" accanto a "La mia quota": importo ÷ persone, anche nelle
spese delle vacanze (`gruppoCampi`, `gruppoDividi`; `t.pers`); la quota resta modificabile a mano.
Bilancio › Tasse (su telefono in Altro, su schermo largo voce "Tasse"): versamenti F24, saldo e acconti come uscite
(`cat:"Tasse e imposte"`, `sub` = imposta, `det` = versamento, `imp` = anno d'imposta, proposto: acconto = anno del
pagamento, saldo = anno prima). Riepilogo per anno: versato, di cui acconti, per imposta, per anno d'imposta. Contano anche
le uscite con categoria Tasse/Imposte/F24 già segnate.
Bilancio › Vacanze (su telefono in Altro, su schermo largo voce "Vacanze"; sezione `vacanze`: [{id, nome, dal, al, chiusa}]):
le spese della vacanza sono movimenti con `vac` = id (cat "Vacanze", sub = nome, det = categoria): muovono conto/carta ma
`spesa(t)` = 0 e non compaiono nei Movimenti né nel Mensile (`periodTx`, Mensile e `mxMov` escludono `t.vac`): si vedono solo
nella pagina Vacanze. "Fine vacanza" chiede l'ultimo giorno (`v.al`) e crea un totale per ogni mese (`vacTot`, id
`vac_<id>_<AAAA-MM>`): la spesa di quel mese all'ultimo giorno del mese, quella del mese di fine al giorno di fine (es. 31 gennaio
e 5 febbraio). Contano nelle uscite e non muovono soldi; `vacSync` li tiene aggiornati; "Riapri" li toglie. Le vacanze chiuse col
vecchio totale unico (`vac_<id>`) passano ai totali per mese una volta (`vacMigra`, segno `S.opz.vacMesi`). Acquisto di gruppo anche
sulle spese della vacanza (`quota`, rimborsi `t:'rb'` con `gid`): nel totale conta la mia quota (`miaVac`).

Pulsante "Cancella" (Dashboard › Impostazioni, una volta sola): svuota Locali (`locali/locali`) e lo nasconde; nel Bilancio
(`pulisciDati` in bilancio/index.html, chiamata dalla Dashboard) toglie le entrate che non vengono da Lavoro (`lav`) e non sono
di Costamed, Medov, Costa Crociere o CFFT, tutti i movimenti (uscite ed entrate) delle categorie Trading, Locali, Zona
Calda e Investimenti (`CAT_VIA`) e di Lavoro › Serate (`lavoroSerate`; non Pasti fuori › Serate, non le spese delle vacanze;
chi aveva già premuto Cancella li perde una volta all'apertura, `S.opz.pulito3`), Investimenti (sezione `inv`, conti del gruppo Investimenti, anche dalle foto mensili)
e Trading, con le sezioni; cancella tutti i backup (cloud e dispositivo) e ne fa uno nuovo. Segno: `dashboard/pulizia` (cloud),
`S.opz.pulito` (Bilancio) e `localStorage dg:pulizia`: con il segno Locali, Investimenti, Trading e il pulsante non si vedono più.
Prima di cancellare chiede una password di recupero (2 volte, almeno 8 caratteri; non si salva da nessuna parte) e mette da parte
una foto di tutto (`Cassaforte.salvaRiserva`: come un backup, cifrata con PBKDF2 600.000 + AES-GCM da quella password e poi con
la chiave della cassaforte, in `dashboard/bk_cache`, fuori da backup, elenco, ripristini e cancellaBackup); la riapre per
controllarla e solo allora cancella. Recupero: Dashboard con `#recupero` nell'indirizzo (nessun pulsante) → password →
`apriRiserva` + `ripristina`, poi `dashboard/pulizia` = `{ripreso}` (le regole non lasciano cancellare la voce: vale pulito solo
se `il` è più recente di `ripreso`) e via `dg:pulizia`: tornano tutto e il pulsante Cancella. Password dimenticata = dati persi.

Lavoro › Fatture: in "Da fatturare" e nella finestra "Fattura…" solo importi **lordi** (quelli scritti in fattura): righe, totale
lordo da fatturare; niente netto né extra. Il netto resta in "Fatturate, da incassare" (quello che arriva).

Palestra (programma col metodo 6-8-10-12): ogni peso o ripetizione cambiati mentre ti alleni si salvano subito sull'esercizio
del muscolo (`usati`, anche senza spuntare la serie) e l'allenamento dopo parte da lì (`prossimi(e)`: usati, se no dal ×5).
Cambiando il ×5 in Programma gli `usati` di quell'esercizio si azzerano e si riparte dal ×5 nuovo.
Scheda del giorno: gli esercizi in uso dei due muscoli si alternano (`alternati(ordine)`): uno del muscolo con la priorità, uno
dell'altro, e così via (Dorso 1, Tricipiti 1, Dorso 2, Tricipiti 2…); quelli in più di un muscolo restano in fondo.
Giorno saltato (`giornoSaltato`): se l'ultimo giorno di allenamento del programma prima di oggi (entro 7 giorni) non ha un
allenamento salvato, nella scheda di oggi (e nell'allenamento aperto) compare "Hai saltato …" con un menu per ogni suo muscolo
che oggi non c'è (già scelto il primo esercizio in uso): "Aggiungili" li mette in fondo all'allenamento (`recupero` = data
saltata, etichetta "recupero di martedì"); "No, grazie" vale per oggi (`localStorage pal:recupero:AAAA-MM-GG` = "no").
Il consiglio sparisce solo mentre i suoi esercizi sono nell'allenamento aperto o se quello di oggi è salvato: annullato, torna.
Stand-by (infortunio): spunta per ogni esercizio nel muscolo in Programma (`e.pausa`). Un esercizio in stand-by non è "in uso"
(`inUso` lo esclude): non entra nell'allenamento, nella proposta del bimestre né nel recupero; resta in fondo all'elenco e
l'import della scheda pesi lo lascia in stand-by.

Mezzi: "Pagamento a rate" (numero rate + servizio) anche nei moduli con "Pagato con" che creano una spesa (cambio pezzi/gomme,
tagliando, manutenzione, bollo, assicurazione, revisione, carrello, dotazioni; non i rifornimenti; le Spese l'avevano già):
`pagRateCampi`, `pagGet`/`pagSet` → `installments`, `installmentCount`, `installmentService` sulla scheda e sulla spesa. Bilancio
ne fa un piano rate (importo ÷ rate, prima rata il giorno dell'acquisto), anche per una spesa già importata e messa a rate dopo.
Spese dei mezzi segnate nel Bilancio → copia in Mezzi (`mezziSync`): importo vero anche se a rate (`mzImporto`, non `spesa(t)`),
"Pagato con" e rate (`pagMezzi`: pagId, paymentMethod, installments/Count/Amount/Service dal piano `t.rata`). Le gomme
(`isGomme`: "gomm"/"pneumatic" nel dettaglio o nella nota) vanno in Manutenzione ordinaria e nello storico del pezzo Gomme
(`<mezzo>_parts`, `registroDi`), dove in Mezzi si segnano i km; le copie vecchie si correggono al caricamento (`correggiCategorie`).
In Mezzi accanto alla data delle spese (anche in "Attività recente") c'è il pagamento e "3 rate PayPal da …" (`fmtPaymentSub`).
Durata dei pezzi (Mezzi › Manutenzione, ordinaria e straordinaria, tagliando e componenti; motore del gommone in ore): sotto ogni
cambio "Durato X km · N anni e M mesi" fino al cambio dopo, sull'ultimo "In uso da" (km del veicolo `kmTotali`, ore `totalEngineHours`),
e nel titolo "il precedente X km" (`durataPezzo`, `durataPrecedente`, `fmtTempo`, `fmtMigliaia`).

Finestre e fogli (Dashboard, Bilancio, Palestra, Lavoro, Locali, Mezzi) non si chiudono toccando fuori: solo ✕, Annulla o
Salva (si chiudevano per sbaglio). Larghezza: Panoramica fino a 1680 px, dentro un'app la scheda fino a 2200 px; Bilancio
(schermo largo) fino a 1700 px.
Doppia scheda (Dashboard, schermo ≥1280 px, dentro un'app): pulsante in alto a destra (`#b-doppia`) → menu con le altre app;
a sinistra l'app in vista, a destra quella scelta (`doppia`, ricordata in `dg:doppia`). Dalla barra si cambia quella di
sinistra; scegliendo quella di destra si scambiano. Bilancio (iframe `bil`, posizionato da `dimensiona`) può stare a sinistra o a
destra. "Una scheda sola" la chiude; nella Panoramica e su schermi stretti c'è una scheda sola.
Diagnosi: se dopo 15 secondi i dati del Bilancio non arrivano, la Panoramica mostra il riquadro `#diagnosi` con gli errori
dell'apertura del Bilancio (`window.__errori`, raccolti dal primo script di bilancio/index.html), il messaggio della sua schermata
d'accesso, la rete e la versione, con "Apri Bilancio" e "Ricarica". Nella Panoramica ogni pezzo (agenda, riquadri Palestra e Lavoro,
calendario, Google) si disegna con `prova(dove, fn, altrimenti)`: se uno va in errore gli altri si vedono e #diagnosi dice dove
(`erroriDash`, con file e riga).
Salvataggio rifiutato (permission-denied) con la passphrase giusta: quasi sempre l'accesso a Firebase scaduto con l'app in
sottofondo (iPhone). `Cassaforte.scrivi` rinnova l'accesso (`rinnovaAccesso`, getIdToken(true)) e riprova una volta; Bilancio
(`cloud.fail`) fa lo stesso prima di dire che le regole rifiutano. Le regole Firestore non sono cambiate dal 19 novembre.
