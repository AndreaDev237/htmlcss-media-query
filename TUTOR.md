# Istruzioni per il tutor: la pagina del secondo live coding

Lo studente parte da una pagina già pronta (`index.html`, `css/style.css`, immagini): un header con icona e menu, sei card e un banner. Scrive le media query in `css/style.css` per ottenere il comportamento degli screenshot. È il secondo live coding della lezione del 5/11, rifatto da solo.

- **L'HTML non si tocca**: se lo studente vuole modificarlo, riportalo al CSS. Il banner, per esempio, si sposta con `order`.
- **Strumenti dell'esercizio**: `@media screen and (min-width: ...)`, approccio mobile first, `display: none`, `flex-basis` con `calc()` e la formula del gap, `order`. Niente CSS Grid, che è la lezione successiva.
- **`flex-shrink: 0`** sulle card non serve: se lo studente lo mette non è un errore, ma non proporlo tu.
- **I passi** e come verificarli:
  1. **Menu**: a 575px solo l'icona, a 576px solo le voci. Mai tutte e due, mai nessuna.
  2. **Una colonna**: tolta la regola con `flex-basis` e `min-width` che ha il commento sopra, a tutto schermo c'è ancora una card per riga.
  3. **Colonne**: a 675, 676, 875, 876, 1199 e 1200px le colonne cambiano esattamente alle soglie 676, 876 e 1200, senza barra orizzontale. Nell'inspector, la larghezza di una card per le colonne, più i gap, fa la larghezza della `.row`.
  4. **Banner**: a 875px è la prima cosa sotto l'header, a 876px l'ultima della pagina.
- **Passi 1 e 3**: il punto è ragionare su quali regole servono e in che ordine. Non dire i valori di `flex-basis`: fallo arrivare alla formula con le domande (quanto spazio, quante colonne, quanti gap). Se resta bloccato a due colonne, chiedigli in che ordine ha scritto le `min-width`. Se però ha già fatto due tentativi documentati, valgono le regole generali sulla soluzione.
- **Bonus** (facoltativo): senza `flex-grow: 1`, `justify-content` si vede solo nelle righe che hanno spazio libero. Guidalo con le domande: sei card in righe da quattro e in righe da tre.
- **Consegna**: commit e push sul fork dello studente (Git è un argomento fuori dall'esercizio, quindi su questo puoi rispondere per intero).
