# Il mio sito — guida per modificarlo da solo

Questo è il sito personale di Luca Melani, pubblicato con GitHub Pages.
Il sito è fatto solo di file HTML e CSS scritti a mano: niente programmi da
installare, niente "build". Quello che vedi nei file è esattamente quello che
GitHub mette online.

---

## 1. Com'è fatto il sito

```
index.html            → home page
notes.html            → elenco delle dispense
projects.html         → elenco dei progetti
about.html            → perché esiste il sito, disclaimer, licenze
tesi.html             → pagina della tesi triennale
latex-workflow.html   → tutorial su LaTeX (pagina lunga, ha un suo stile in più)

style.css             → l'aspetto di TUTTO il sito (colori, caratteri, spazi)
dispense/             → qui vanno i PDF delle dispense (crea la cartella al primo PDF)
thesis/               → il PDF della tesi
workflow-assets/      → immagini, stile e download del tutorial
LICENSE.md            → licenza CC BY-NC-SA 4.0
.nojekyll             → file vuoto: dice a GitHub di pubblicare i file così come sono
```

Ogni pagina ha sempre gli stessi quattro pezzi, nello stesso ordine:

1. `<head>`: titolo della scheda del browser e collegamento a `style.css`;
2. `<header class="site-header">`: la barra in alto con i link;
3. `<aside class="sidebar">`: la colonna a sinistra con i tuoi dati;
4. `<main class="content">`: il contenuto vero della pagina, **l'unica parte che cambia**.

Poi c'è il `<footer>` in fondo.

### HTML in trenta secondi

L'HTML è testo racchiuso in *tag*: `<p>…</p>` è un paragrafo, `<h1>…</h1>` il
titolo principale, `<h2>` un sottotitolo, `<a href="pagina.html">…</a>` un link,
`<strong>` il grassetto, `<em>` il corsivo. Tutto quello che sta tra `<!--` e
`-->` è un **commento**: il browser lo ignora, serve solo a te.

L'attributo `class="..."` dà un nome a un elemento, e `style.css` decide come
appaiono gli elementi con quel nome. Per esempio `class="note"` produce il
riquadro grigio del disclaimer.

---

## 2. Vedere le modifiche prima di pubblicarle

Il modo più semplice è aprire `index.html` con doppio clic: si apre nel browser.
Dopo ogni modifica salvi il file e premi F5 nel browser.

Più comodo: in VS Code installa l'estensione **Live Server** (di Ritwick Dey),
apri la cartella del sito, clic destro su `index.html` → *Open with Live Server*.
La pagina si aggiorna da sola ogni volta che salvi.

---

## 3. Aggiungere una dispensa

1. Dai al PDF un nome semplice, minuscolo e senza spazi, per esempio
   `iqft.pdf`, e mettilo nella cartella `dispense/`.
2. Apri `notes.html`. Dentro c'è un commento con un modello già pronto:

   ```html
   <article class="entry">
     <h3><a href="dispense/NOME-FILE.pdf">Course name</a></h3>
     <dl class="details">
       <dt>Lecturer</dt><dd>Prof. Name Surname</dd>
       <dt>Academic year</dt><dd>2026/27, first semester</dd>
       <dt>Language</dt><dd>English</dd>
       <dt>Published</dt><dd>day month year</dd>
       <dt>Last update</dt><dd>day month year</dd>
     </dl>
     <p>What the notes cover and how they are organised.</p>
   </article>
   ```

   Copialo **fuori** dal commento (sotto `<h2>Notes</h2>`), cambia nome del file,
   titolo, docente, date e descrizione. Il blocco già pronto di IQFT è un buon
   esempio da guardare. `<dl>` è un elenco di coppie: `<dt>` è l'etichetta,
   `<dd>` il valore. Se ti serve un campo in più, aggiungi un'altra coppia.
3. Quando aggiorni il PDF, sostituisci il file con lo stesso nome e cambia solo
   la data di *Last update*.

Le dispense più recenti mettile in alto. Un progetto nuovo si aggiunge allo
stesso modo in `projects.html`.

---

## 4. Cambiare l'aspetto

Apri `style.css`: in cima ci sono le **variabili**, cioè i valori usati ovunque.

```css
--ink:    #222;      /* testo principale */
--accent: #2b6a9e;   /* colore dei link */
```

Cambia `--accent` e cambiano tutti i link del sito. I colori si scrivono in
esadecimale (`#rrggbb`); in VS Code, passando col mouse sopra un colore, compare
un selettore. Ogni blocco del file ha un commento che dice a cosa serve.

Per aggiungere una tua foto nella colonna laterale: crea la cartella `images/`,
mettici la foto (es. `luca.jpg`) e togli i segni di commento attorno a
`<img class="avatar" …>`.

### Cambiare una cosa che compare in tutte le pagine

Barra in alto, colonna laterale e footer sono ripetuti in ogni pagina (è il
prezzo di non usare programmi). Per cambiarli ovunque in un colpo solo usa in
VS Code **Cerca e sostituisci nei file**: `Ctrl+Shift+H`. Per esempio cerca
`github.com/lookka` e sostituisci con `github.com/lucamelani`.

### Aggiungere una pagina nuova

Copia `about.html`, rinominala (es. `reading.html`), cambia il `<title>`, svuota
il `<main>` e scrivici dentro. Poi aggiungi il link nella barra in alto di
**tutte** le pagine (con `Ctrl+Shift+H` o a mano). Nella pagina nuova metti
`aria-current="page"` sul suo link: è quello che lo fa apparire in grassetto.

---

## 5. Pubblicare le modifiche

Il sito online è il contenuto del ramo `main` del repository: ogni volta che
mandi una modifica su GitHub, dopo un minuto circa è online.

### Con VS Code (consigliato)

La prima volta clona il repository: in VS Code `Ctrl+Shift+P` →
*Git: Clone* → incolla l'indirizzo del repository → scegli una cartella.

Poi, ogni volta:

1. modifichi i file e controlli il risultato nel browser;
2. apri il pannello **Source Control** (`Ctrl+Shift+G`): vedi i file cambiati;
3. scrivi un messaggio breve (es. "Aggiunta dispensa IQFT") e premi **Commit**;
4. premi **Sync Changes** (o *Push*).

Dal terminale è lo stesso:

```bash
git add .
git commit -m "Aggiunta dispensa IQFT"
git push
```

### Dal sito di GitHub

Per una piccola modifica puoi aprire il file sul sito di GitHub, premere la
matita, modificare e premere *Commit changes*. Per caricare un PDF:
cartella `dispense` → *Add file* → *Upload files*.

### Se qualcosa va storto

Ogni commit è una fotografia del sito. Nella pagina del repository, *Commits*
mostra la cronologia: puoi vedere e recuperare qualunque versione precedente.
Niente di quello che pubblichi va perso.

---

## 6. Cambiare indirizzo in `lucamelani.github.io`

L'indirizzo `NOME.github.io` dipende dal tuo **nome utente** GitHub, quindi per
cambiarlo devi rinominare l'account.

1. Apri `https://github.com/lucamelani`: se dà errore 404, il nome è libero.
2. GitHub → foto in alto a destra → **Settings** → **Account** →
   **Change username** → `lucamelani`.
3. Apri il repository (ora `lucamelani/lookka.github.io`) → **Settings** →
   in *Repository name* scrivi `lucamelani.github.io` → **Rename**.
4. **Settings → Pages**: controlla che sia *Deploy from a branch*, `main`,
   `/(root)`. Dopo qualche minuto il sito è su `https://lucamelani.github.io`.
5. Nella cartella del sito sul tuo PC, aggiorna l'indirizzo del repository:

   ```bash
   git remote set-url origin https://github.com/lucamelani/lucamelani.github.io.git
   ```

6. Con `Ctrl+Shift+H` sostituisci `github.com/lookka` con `github.com/lucamelani`
   in tutte le pagine, poi commit e push.

Attenzione: il vecchio indirizzo `lookka.github.io` **smette di funzionare**
(GitHub fa il reindirizzamento per i repository, non per i siti Pages). Se lo
hai già dato a qualcuno, comunicagli quello nuovo.

---

## 7. Pyxis

La pagina di Pyxis e la cartella `pyxis-assets/` sono state tolte dal sito
l'8 novembre 2026, ma restano nella cronologia del repository. Per
recuperarle, dal terminale nella cartella del sito:

```bash
git log --oneline -- pyxis.html        # trova il commit in cui è stata tolta
git checkout <commit>^ -- pyxis.html pyxis-assets
```

(`<commit>^` vuol dire "il commit appena prima di quello".)
