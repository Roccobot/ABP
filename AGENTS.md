# AGENTS.md: le regole di `Roccobot/ABP`

> **Cos'è questo file.** Quello che ogni agente legge all'avvio in questo repo: Codex lo legge
> da sé, Claude Code lo importa da `CLAUDE.md`. Contiene due blocchi: il
> **nucleo universale**, copiato da `rules/Core.md` di `Roccobot/tools` e da modificare solo là,
> e il **nucleo del repo**, cioè le sue regole in una riga col rimando a `Rules.md`, che ne dà il
> testo completo e il perché.
> ⚠️ **`Rules.md` non si carica da sé, su nessuna piattaforma** (dal 2026-10-10): si legge per
> intero prima di lavorare su una cosa di cui parla, e le righe qui sotto dicono in quale sezione.

<!-- core:begin (generated from rules/Core.md: edit there, never here) -->

# Core.md: cartello d'avvio e salvagente universale

> **Versione**: 3.44
>
> **Cos'è questo file.** L'ingresso snello che ogni agente riceve in `AGENTS.md` tramite
> `core-sync`: indirizza alla fonte unica delle regole in **One AI Memory (OAM)** e conserva solo
> il salvagente non derogabile nel caso raro in cui OAM sia irraggiungibile. Si modifica **qui**
> (`Roccobot/tools/rules/Core.md`), mai negli `AGENTS.md` dei repo, e la sua copia in OAM
> (`regole-condivise/nucleo.md`) si allinea nello stesso giro.

## 📜 Niente cronistoria nei file di regole

- **I file di regole e la documentazione operativa dei progetti dicono come stanno le cose adesso
  e perché, in poche righe.** Niente date di rilascio, storia delle versioni, formule come `fino
  al` o `dalla`, racconto di chi ha chiesto che cosa e quando, sigle di scelte, bug superati, e
  niente versioni di siti, app o script.
- **Un dato che cambia non si scrive: si dice dove si legge** (lo script, la configurazione, il
  manifest). Un valore normativo vive una volta sola, nella fonte che lo stabilisce; i documenti a
  uso interno riportano solo i numeri che servono alla loro funzione.
- **La storia vive in git, in `rules/Changelog.md` e in `docs/Removed.md`**; le copie storiche in
  `archive/` di `tools` si consultano quando servono e restano fuori dalle letture di avvio.

## 🧭 Avvio obbligatorio (One AI Memory)

- L'utente è **Rocco Casadei, a.k.a. Roccobot**: graphic designer e fotografo, con nozioni di
  sviluppo ma non programmatore. In chat gli si dà del **tu**.
- **Fonte unica delle regole**: One AI Memory (`https://one-ai-memory.roccobot-b90.workers.dev/mcp`).
  Prima di toccare un repo chiama `memory_context` con `project` uguale al nome del repository,
  leggi la scheda `progetti/<repo>.md` e apri con `memory_read` le note integrali pertinenti
  ([Mappa delle regole](https://one-ai-memory.roccobot-b90.workers.dev/memory/regole-condivise/dove-trovare-le-regole.md),
  guida piattaforme in `avvio-dei-progetti/piattaforme.md`, regole integrali in
  `regole-condivise/universali.md`).
- **Le regole si modificano solo in OAM**: una regola nuova o cambiata va nella sua nota, con
  `memory_edit` e la `version` letta. Fanno eccezione questo nucleo e gli script e le
  configurazioni dei repo. Nei repo dei progetti `Rules.md` è un rimando con i titoli delle
  sezioni; `Rules.md` dell'hub e di `tools` e `rules/Roccobot.md` sono copie generate ogni giorno
  dall'Action `oam-copies` di `tools` e non si toccano: per avere subito una regola in una copia
  si lancia l'Action a mano.
- **Ripiego senza OAM**: se la connessione MCP non è disponibile, usa le copie generate (anche
  via `rules-proxy`) e i file del repo, e segnalalo. Il brief trans-repo vive in
  `Roccobot/tools/.memo/LATEST.md`; un progetto con una nota in `consegne/` di OAM tiene lì la sua
  consegna.
- **Skill**: in `.agents/skills/` (con `.claude/skills` come collegamento); quelle di casa nascono
  in `tools`, quelle di terzi vivono nell'hub.

## ⚖️ Priorità

1. Le istruzioni esplicite dell'utente nella sessione corrente.
2. Le regole del repo in cui si lavora (scheda e note in OAM, più il nucleo del repo sotto).
3. Le regole universali (`regole-condivise/universali.md`).

Un file più specifico vince **dove parla**, e il suo silenzio non è una deroga.

## 🔒 Salvagente non derogabile (vale sempre, anche senza OAM)

- **Segreti solo lato server**: mai password, token o PAT nel sorgente, nel client, nel
  `localStorage`, in base64, nelle note OAM o in chat. `RULES_PASSWORD` e `ONE_AI_MEMORY_TOKEN`
  si leggono a runtime e non si stampano mai.
- **Mai `innerHTML`**: il testo nel DOM si scrive con `textContent` o componendo nodi.
- **Asset dell'utente intoccabili**: ciò che Rocco mette in `res/` e il suo logo personale non si
  toccano; icone e immagini restano originali.
- **Allineamento al remoto prima di toccare un file**: `git -C <repo> fetch origin <principale>`,
  poi a sé `git -C <repo> rev-list --left-right --count origin/<principale>...HEAD`; col primo
  numero sopra zero ci si allinea. Si lavora sul ramo principale (`main`, o `master` nell'hub),
  senza force-push né operazioni distruttive a albero sporco.
- **Conferma esplicita per l'alto impatto**: infrastruttura, segreti, admin, breaking change,
  modifiche strutturali e main release.
- **Fonti alla lettera**: ciò che non è attestato non si scrive, e un'affermazione non è una
  verifica.

## 🗣️ Lingua, caratteri e controlli prima della scrittura

- **Tutto ciò che l'utente legge è in italiano** (chat, descrizioni degli strumenti, domande,
  artefatti, commit e PR), registro preciso e non formale, senza calchi dall'inglese né formule
  colloquiali. Critica prima dell'accordo, fonti citate, niente spoiler.
- **Caratteri vietati**: niente em-dash né en-dash (usa due punti, virgola, parentesi, punto o
  trattino breve `-`), solo apice dritto `'`, niente caporali salvo deroghe registrate, tre punti
  `...`, accenti veri anche maiuscoli (`È`), numeri all'italiana e fuso di Roma.
- **Controlli solo prima della scrittura (mai sulle risposte in chat)**:
  - **Claude Code**: automatico a monte tramite `PreToolUse` (`hooks.py`), incluse le scritture
    MCP di OAM (`memory_write`, `memory_edit`, `memory_append`).
  - **Antigravity e Codex**: routine pre-scrittura con `refcheck.py` (`.memo/scripts/` dell'hub)
    su regole, `--diff`, `--text` e `--oam ai-memory`, più `.githooks/` attivi.
  - **Agenti senza script**: applicano il nucleo anti-errore di questa sezione prima di scrivere.
- **Autonomia e cancello**: **Claude Code** e **Antigravity** hanno la stessa autonomia operativa
  (conferma solo su richieste ambigue, esito incerto, modifiche strutturali/estetiche non ordinate
  e main release); gli altri agenti chiedono prima di modificare. Ogni commit include `Agent: <nome>`
  e il lavoro su più passi si registra prima nel brief o nella consegna OAM.

<!-- core:end -->

## 🧭 Il nucleo di `ABP`

- **Che cos'è**: 'Roccobot ABP' (per l'utente anche 'Regole AdBlock' o 'Regole Adguard'), le
  liste di filtri AdBlock/AdGuard del repo `Roccobot/ABP`, servite da GitHub Pages all'indirizzo
  `https://roccobot.github.io/ABP/`. È un progetto distinto da 'I Grandi di Arda'. `Rules.md` ha
  una sezione sola, quindi i rimandi qui sotto nominano la sua **voce**.
- **Due file alla radice del repo**: `RoccobotFilters.txt` è la lista di **blocco**,
  `RoccobotWhitelist.txt` quella delle **eccezioni** (`@@||...`). 'Aggiungi alle regole di blocco'
  va nel primo, 'aggiungi un'eccezione' o 'metti in whitelist' nel secondo (`Rules.md`, voce 'Due
  file, due scopi'). I sinonimi delle due liste vivono in `Roccobot.md` § '📦 Terminologia e
  convenzioni di scambio file'.
- **Ramo principale `main`**, e ci si lavora direttamente.
- **Versione: niente SlimVer, una data per lista**. Ogni file contiene in testa
  `! Last updated: AAAA-MM-GG`, che è la sua fonte unica e si aggiorna a ogni commit che ne tocca
  il contenuto (`Rules.md`, voce 'Versione').
- **Verifica di pubblicazione**: dopo il push si legge l'header `! Last updated:` della lista
  pubblicata (`https://roccobot.github.io/ABP/RoccobotFilters.txt` o
  `https://roccobot.github.io/ABP/RoccobotWhitelist.txt`) e lo si confronta con quello del commit
  (`Rules.md` dell'hub § '🌿 Branch, allineamento e push').
- **Schema delle eccezioni**, la cui fonte è la legenda in testa a `RoccobotWhitelist.txt`: ogni
  eccezione attiva ha `$important`; banche, pagamenti, finanza, assicurazioni e PA/identità
  hanno in più la riga `$document,important`; i widget di pagamento o di verifica in iframe
  (Stripe e simili) usano `$document,subdocument,important` (`Rules.md`, voce 'Schema delle
  eccezioni').
- **`@@||dominio^$important` copre già tutti i sottodomini e tutti i percorsi**: chi chiede di
  whitelistare 'anche i sottodomini' chiede ciò che c'è già. L'unica aggiunta utile è la riga
  `$document,important`, che disattiva cosmetiche e scriptlet (`Rules.md`, voce su `digicert.com`).
- **Tre livelli di blocco, e servono tutti**: le voci nude (`dominio.tld`) sono regole DNS, cioè
  quello che gira sul telefono; le `||dominio^` agiscono nel filtraggio di contenuto, dove c'è un
  blocker nel browser; le cosmetiche `##` esistono solo lì. Una pubblicità coperta dalle sole
  cosmetiche resta visibile sul telefono, e una coperta dal solo blocco di rete lascia in pagina
  lo spazio vuoto del contenitore, che va nascosto con una cosmetica (`Rules.md`, voci su
  Jerkmate e su ANSA).
- **Una cosmetica si aggancia a ciò che non cambia**: la relazione fra elementi
  (`p:has(+ iframe[...])`), un parametro dell'URL, un `data-testid`; mai le classi hashate, che
  cambiano a ogni build. Il livello del contenitore si misura risalendo dal DOM reale, perché un
  livello più su porta via anche i risultati; il CSS puro vale anche nei blocker che non
  conoscono ExtCSS (`Rules.md`, voci su Jerkmate e su Qwant).
- **Facebook, sidebar destra**: si riconosce per contenuto (il titolo esatto 'Contatti'), perché
  anche la colonna dei commenti del visualizzatore foto è un `complementary`. ⚠️ Quel
  visualizzatore ha due strutture (aperto dal feed è dentro un `dialog`, dopo un ricaricamento è
  una pagina `/photo/` senza dialog): una modifica si prova con **entrambe** le aperture
  (`Rules.md`, voce su Facebook).
- **Come si prova una modifica**: un refresh del browser non riscarica le liste, e l'aggiornamento
  manuale dei filtri si può chiedere una volta all'ora. La prova si fa nelle regole personalizzate
  di AdGuard, con **due** righe: l'eccezione `dominio#@#<selettore vecchio>`, che disattiva la
  regola ancora in vigore nella lista scaricata, e poi la regola nuova (`Rules.md`, voce su
  Facebook).
- **`ERR_CONNECTION_RESET` su un sito solo, o le sole immagini che mancano**: prima delle liste si
  guarda la protezione anti-typosquatting del profilo AdGuard DNS, che riscrive la risposta con un
  IP di AdGuard. Se a somigliare a un marchio noto è il server delle immagini (`sbito.it` per
  `subito.it`), la pagina si carica e mancano le foto. La
  firma è 'MODIFICATO' con `NOERROR` nel registro delle query; il rimedio è 'Sblocca dominio' nel
  registro, perché un'eccezione `@@` agisce sul contenuto e non sulla risposta DNS. Lo sblocco
  scrive una regola utente del server, che agisce solo con le regole utente attive: se non ha
  effetto si guarda quell'interruttore, non le cache (`Rules.md`, voce su `ERR_CONNECTION_RESET`).
- **Brave: si blocca ciò che è opzionale, mai ciò che serve al funzionamento del browser**.
  Restano liberi `go-updater`, `componentupdater`, `brave-core-ext.s3`, `crlsets`,
  `safebrowsing`, `variations` e `sync-v2`, che ha anche la sua eccezione. ⚠️ Bloccare
  `brave-core-ext.s3.brave.com` o `componentupdater` ferma gli aggiornamenti dei componenti,
  filtri compresi, con un sintomo che arriva settimane dopo. Dopo ogni aggiunta in quest'area si
  rifà la verifica con uno script, voci nude comprese, perché sono sottostringhe (`Rules.md`,
  voce su Brave).
- **Le autorità di certificazione restano libere**: da lì passano OCSP, CRL e certificati
  intermedi, e bloccarle fa fallire la validazione dei certificati con un errore di connessione
  non sicura. L'eccezione vale come presidio contro le liste di terzi (`Rules.md`, voce su
  `digicert.com`).
- **Una pubblicità vista da mobile non si toglie con uno userscript**: il browser mobile in uso
  non ne esegue, e ogni userscript ha uno scopo suo (`Rules.md`, voci su Jerkmate e su Qwant).
- ⚠️ **Qwant non si misura dal container**: risponde `403` a ogni ricerca e la regione è Stati
  Uniti, quindi nessun annuncio arriva; la conferma di una regola su Qwant la dà il telefono
  (`Rules.md`, voce sulla card dell'inserzionista).
- **Scelte dell'utente, da concordare prima di cambiarle**: la whitelist totale di `workers.dev`
  e `pages.dev` (domini condivisi, restringibile ai sottodomini `roccobot-b90`), `variations.brave.com`
  libero, il promo ANSA 'Abbonati' nascosto. Toccarle è una decisione, non una correzione
  (`Rules.md`, voci su Cloudflare, Brave e ANSA).
