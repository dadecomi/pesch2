
# Giro Pescheria – PWA (v2)

- **Calcolatrice** funzionante con invio rapido del risultato nel campo Quantità
- **Multi-movimenti per prodotto**: puoi registrare sia **Normale** sia **SAS** (anche più volte) nello stesso giro
- **Riepilogo** del giro (totali e per prodotto) + **storico giri** (riapri quando vuoi)
- **Aggiunta nuovo prodotto** da popup, salvato in **IndexedDB**
- **Excel .xlsx** con fogli `Inventario`, `Solo SAS`, `Riepilogo`
- **Condivisione** via Web Share API e invio via **EmailJS** (opzionale)
- **Offline-first**: dati salvati localmente, recuperabili dopo ore/giorni

## Import prodotti
In Home → “Importa prodotti”: una riga per prodotto in formato:
```
Nome | UM | Barcode | Tipo
```
(es. `Branzino 300/400 | kg | 1234567890123 | Allevamento`)

## Sessioni
Ogni giro ha un ID tipo `S20250118-0930`. Puoi **chiudere/riaprire** giri in **Storico**; il riepilogo mostra i movimenti registrati.

## Nota sulle librerie
La prima apertura con internet mette in cache `xlsx` ed `emailjs` per l'uso successivo offline (export e invio).
