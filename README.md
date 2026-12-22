# Fantateam

Gioco da live per 4 giocatori: si compra una squadra di 5 personaggi di Dragon Ball, si scommette sulle sfide degli altri e si vince il torneo. Gli scontri si combattono nel gioco di Dragon Ball (CPU contro CPU); questa pagina gestisce tutto il resto e mostra un banner da mettere in sovrimpressione con OBS.

Tutto sta in `index.html`: si apre con un doppio clic, anche senza internet.

## Regole

**Draft.** Ognuno parte con 1000 danari e sceglie un numero da 1 a 4, che assegna un mazzo di 5 schede. Ogni scheda ha 4 personaggi, uno per fascia di prezzo (0-90, 100-190, 200-290, 300 in su). Se ne compra uno per scheda. I danari avanzati restano.

**Torneo.** Tutti contro tutti: 3 turni da 2 sfide, 5 contro 5 a eliminazione.

| Vittoria | Punti |
|---|---|
| Squadra intatta | 5-0 |
| Da 2 a 4 superstiti | 4-0 |
| 1 superstite | 3-1 |

A pari punti contano, in ordine: scontri diretti, differenza tra uccisioni e morti, danari rimasti.

**Scommesse.** Chi non gioca la sfida punta su 2 personaggi in campo. "Uccide" paga 50 danari per ogni uccisione. "Muore a zero" paga 100 se il personaggio muore senza aver ucciso nessuno. Chi sbaglia non perde nulla.

**Mercato.** Dopo il primo e il secondo turno esce una scheda uguale per tutti. Si può cedere un personaggio, recuperando il 50% di quanto pagato, per comprarne uno. Se più giocatori vogliono lo stesso, si va all'asta.

Danari, punti, premi e lista dei personaggi si cambiano dalle impostazioni.

## Banner per OBS

La pagina ha i comandi dell'host sopra e l'anteprima del banner sotto. "Apri il banner per OBS" apre una seconda finestra con il solo banner, sempre allineata.

1. In OBS aggiungi una Cattura finestra e scegli "Fantateam banner".
2. Aggiungi alla cattura il filtro Chiave colore, con il colore scelto nelle impostazioni (magenta di serie).
3. Mettila in basso, larga quanto lo schermo.

Il banner mostra da solo: numeri del sorteggio, 4 personaggi della scheda, squadra dopo ogni acquisto, sfida 5 contro 5, mercato, asta e classifica. Con i pulsanti "Mostra squadra" si richiama una squadra in qualsiasi momento. La pagina dell'host deve restare aperta.

## Immagini dei personaggi

Le immagini non sono in questo repository. Da Impostazioni, "Scegli la cartella" legge quelle sul proprio PC e il browser se le ricorda. I nomi dei file attesi sono quelli della tier list di TierMaker sui 161 personaggi (`goku-early.png`, `super-vegeta.png`); per un personaggio aggiunto a mano il file si chiama come lui.

## Tasti rapidi

- Spazio: pulsante giallo o apri scheda
- Freccia sinistra o destra: il personaggio di quel lato elimina l'altro
- Z: annulla
- S: impostazioni
- F: schermo intero

Progetto amatoriale tra amici, non affiliato ai titolari di Dragon Ball.
