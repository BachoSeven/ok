# INDICE

- **ESERCIZIO 1**
  - [Simplesso primale geometrico](#simplesso-primale-geometrico)
  - [Simplesso duale geometrico](#simplesso-duale-geometrico)
  - [Simplesso primale algebrico](#simplesso-primale-algebrico)
  - [Simplesso duale algebrico](#simplesso-duale-algebrico)
- **ESERCIZIO 2**
  - **Albero dei cammini minimi con pesi positivi**
    - [Contiene un ciclo](#contiene-un-ciclo-spts)
  - **Albero dei cammini minimi con pesi negativi**
    - [Grafo aciclico](#grafo-aciclico-sptacyclic)
    - [Grafo ciclico](#grafo-ciclico-sptl)
  - [Condizioni di Bellman](#le-condizioni-di-bellman)
  - **Flusso**
    - [FLUSSO DI COSTO MINIMO](#flusso-di-costo-minimo)
    - [FLUSSO DI COSTO MASSIMO (1 VALORE)](#flusso-di-costo-massimo-solo-1-valore)
    - [FLUSSO DI COSTO MASSIMO (2 VALRORI)](#flusso-di-costo-massimo-2-valori)
- **ESERCIZIO 3**
  - [TSP](#tsp)
  - [PLI](#pli)

# ESERCIZIO 1

## Simplesso Primale Geometrico

- Disegnare la zona ammissibile

Data una base $B=\lbrace i,j\rbrace$

- Disegnare il punto di intersezione tra $A_i, A_j$
- **Soluzione di base primale**:
  - _Ammissibile_: $x$ è un vertice del poliedro della zona ammissibile
  - _Non ammissibile_: $x$ non è un vertice del poliedro della zona ammissibile
  - _Degenere:_ altre rette oltre quelle di base incidono su $x$
  - _Non degenere:_ solo le rette di base incidono su $x$

- Disegno il cono con $A_i, A_j$ e vedo se il vettore $c$ gli appartiene.
- Scrivere i segni di $y_i, y_j$ in base ai segni di $A_i,A_j$ affinché $c$ appartenga al cono generato da questi
- Calcolare $h = \min\lbrace i \in B~:~y_i < 0\rbrace$

- **Soluzione di base duale**:
  - _Ammissibile_: $y_i, y_j \geq 0$
  - _Non ammissibile_: $y_i, y_j \leq 0$
  - _Degenere_: $y_i,y_j=0$
  - _Non degenere_: $y_i,y_j \neq 0$

- $B(h)=0,1$ indica la posizione del valore $h$ in $\overline{y_B}$ (tipo puntatore)
- Calcolo la **direzione di crescita** $\xi = -A_B^{-1}u_{B(h)}$. Dove
  - $u_{B(h)} = [1 ~~~~~ 0]^T$ se $B(h) = 0$
  - $u_{B(h)} = [0 ~~~~~ 1]^T$ se $B(h) = 1$

  Se ad esempio fosse $B(h) = 0$

  $$
  \begin{cases}
    A_i \overline{\xi_i} = -1 \\
    A_j \overline{\xi_j} = 0
  \end{cases}
  $$

  Se invece fosse $B(h) = 1$

  $$
  \begin{cases}
    A_i \overline{\xi_i} = 0 \\
    A_j \overline{\xi_j} = -1
  \end{cases}
  $$

  Disegno la direzione di crescita sul grafico, lungo la retta uguale a $0$ nel sistema, nel verso opposto alla retta posta uguale a $-1$ nel sistema

- Calcolo $k$
  - Se la base primale è degenere, allora $k$ è l'indice non in base che è incidente su $x$
  - Se la base primale è non degenere, allora guardo la figura e vedo quali vincoli rompe la freccia della direzione di crescita. Si prende il minore tra tutti questi

**CAMBIO BASE** $B = \lbrace i,j \rbrace \setminus \lbrace h\rbrace \cup \lbrace k\rbrace$

- Itero coi cambiamenti di base fino a quando:
  - La soluzione duale è ammissibile
    - Una volta trovata $\overline{y_B}$ ammissibile, questa sarà ottima per il problema duale. Allora $\overline{x_B}$ sarà una soluzione ottima per il problema dato
  - La direzione di crescita è illimitata (non punta verso nessun vincolo).
    - In questo caso il problema primale è superiormente illimitato e di conseguenza la regione ammissibile del problema duale è vuota.

**UNICITÀ DELLE SOLUZIONI**

- **Soluzione ottima primale unica:** Non esistono facce del poliedro (di dimensione
  maggiore di zero) incidenti nel vertice corrispondente a tale soluzione ottima e perpendicolari al gradiente c della
  funzione obiettivo

- **Soluzione ottima primale NON unica:** Esistono facce del poliedro (di dimensione maggiore di zero) incidenti nel vertice corrispondente a tale soluzione ottima e perpendicolari al gradiente c della funzione obiettivo.
  - _Come vederlo?_ Se all'ultima iterazione che ha dato la soluzione ottima $y_i = 0$ allora la faccia del poliedro (la zona ammissibile) data dal vincolo $A_i$ è una soluzione ottima alternativa

.

- **Soluzione ottima duale unica:** Non esistono basi alternative che danno lo stesso risultato

- **Soluzione ottima duale NON unica**: Guardare l'ultimo cono disegnato, cercare una base alternativa che individua la stessa soluzione ottima primale, ma una diversa soluzione duale ammissibile, anch'essa quindi ottima per il duale

## Simplesso Duale Geometrico

- Disegnare la zona ammissibile

Data una base $B=\lbrace i,j\rbrace$

- Disegnare il punto di intersezione tra $A_i, A_j$
- **Soluzione di base primale**:
  - _Ammissibile_: $x$ è un vertice del poliedro della zona ammissibile
  - _Non ammissibile_: $x$ non è un vertice del poliedro della zona ammissibile
  - _Degenere:_ altre rette oltre quelle di base incidono su $x$
  - _Non degenere:_ solo le rette di base incidono su $x$

- Disegno il cono con $A_i, A_j$ e vedo se il vettore $c$ gli appartiene.
- Scrivere i segni di $y_i, y_j$ in base ai segni di $A_i,A_j$ affinché $c$ appartenga al cono generato da questi

- **Soluzione di base duale**:
  - _Ammissibile_: $y_i, y_j \geq 0$
  - _Non ammissibile_: $y_i, y_j \leq 0$
  - _Degenere_: $y_i,y_j=0$
  - _Non degenere_: $y_i,y_j \neq 0$

- **Calcolo $k$:** guardo la figura e vedo quali vincoli hanno le frecce che puntano verso il punto $x$ che sto considerando. Si prende il più piccolo di questi indici

- **Direzione di crescita:**
  - scrivo $\eta_B= A_kA_B^{-1} \Rightarrow A_k=\eta_iA_i + \eta_jA_j$
  - Vedo se $A_k \in cono(\lbrace A_i,A_j\rbrace)$ cambiando in caso i segni e ottenendo $\eta_i, \eta_j$

- Calcolo $h$:
  - Se esiste un $\eta$ del passaggio precedente negativo, allora prendo quello positivo.
  - Se sono tutti e due positivi
    - Se $c$ è parallelo ad $A_k$, scrivo $\frac{\overline{y_i}}{\eta_i} = \frac{\overline{y_j}}{\eta_j}$ e prendo quello con indice minore
    - Se uno tra $y_i, y_j$ è nullo, allora il rapporto con $\eta$ è nullo, quindi in base al segno dell'altro $y$ si prende il minore dei due.
    - Se nessuna delle due opzioni sopra è applicable, vado a tentativi: provo i possibili valori di $h$, e vedo se la base che si creerebbe darebbe luogo ad una soluzione di base duale ammissibile o no (prendo quella ammissibile)
  - Se $\eta_i, \eta_j <0$ (entrambi) allora il duale è inferiormente illimitato e di conseguenza il primale è vuoto. **STOP**, l'algoritmo termina

---

## Simplesso Primale Algebrico

Data una base $B=\lbrace i,j\rbrace$

- Calcolare $A_B$
- Calcolare $A_B^{-1}$
- **Soluzione di base primale**: $\overline{x} =  A_B^{-1} b_B$
  - _Ammissibile_: soddisfa tutti i vincoli in base
  - _Non ammissibile_: esiste un vincolo non soddisfatto
  - _Degenere_: $I(\overline{x}) =\lbrace i,j,k\rbrace$ con $k \notin B$
  - _Non degenere_: $I(\overline{x}) =\lbrace i,j\rbrace$
- **Soluzione di base duale**: $\overline{y} = c A_B^{-1}$
  - _Ammissibile_: $y_i, y_j \geq 0$
  - _Non ammissibile_: $y_i, y_j \leq 0$
  - _Degenere_: $y_i,y_j=0$
  - _Non degenere_: $y_i,y_j \neq 0$
- Calcolare $h = \min\lbrace i \in B~:~y_i < 0\rbrace$
- $B(h)=0,1$ indica la posizione del valore $h$ in $\overline{y_B}$ (tipo puntatore)
- Calcolo la direzione di crescita $\xi = -A_B^{-1}u_{B(h)}$. Dove
  - $u_{B(h)} = [1 ~~~~~ 0]^T$ se $B(h) = 0$
  - $u_{B(h)} = [0 ~~~~~ 1]^T$ se $B(h) = 1$

- Calcolo $A_N \xi$
- Calcolo $k$, considero
  $$J = \lbrace i \in N ~ : ~ A_i \xi >0 \rbrace \qquad \lambda_i = \frac{(b_i - A_i \overline{x})}{A_i \xi}$$
  Li calcolo tutti e pongo $\overline{\lambda} = \min \lbrace \lambda_i~:~ i \in J\rbrace$. Infine pongo
  $$k = \min\lbrace i \in J~:~ \lambda_i = \overline{\lambda}\rbrace$$
  Ovviamente se $J$ è composto da un solo elemento, pongo $k$ uguale a questo.

**CAMBIO BASE** $B = \lbrace i,j \rbrace \setminus \lbrace h\rbrace \cup \lbrace k\rbrace$

- Itero coi cambiamenti di base fino a quando:
  - La soluzione duale è ammissibile
    - Una volta trovata $\overline{y_B}$ ammissibile, questa sarà ottima per il problema duale. Allora $\overline{x_B}$ sarà una soluzione ottima per il problema dato
  - La direzione di crescita è illimitata (ovvero quando ha tutte e due le componenti positive e $J$ è l'insieme vuoto).
    - In questo caso il problema primale è superiormente illimitato e di conseguenza la regione ammissibile del problema duale è vuota.

### In caso di ottimo finito, discutere se la soluzione ottima primale è unica

Le soluzioni ottime del problema primale sono tutte e sole le soluzioni, ammissibili per il primale, che soddisfano le condizioni degli scarti complementari con $\overline{y}$

- Considero l'insieme degli indici delle variabili positive in $\overline{y}$, ad esempio $\lbrace a,b\rbrace$
- Di conseguenza, una soluzione primale che formi con $\overline{y}$ una coppia di soluzioni complementari deve avere i vincoli $1,2$ attivi. Ovvero $A_2 x = b_2$ , $A_1 x = b_1$
- Pongono una delle due variabili, ad esempio $x_1$, uguale ad $\alpha$ e riscrivo l'insieme delle soluzioni. Ad esempio se il vincono attivo fosse stato $-x_1 + x_2 = 2$ ponevo $x_1 = \alpha$ e allora il problema primale ammette infinite soluzioni della forma $(\alpha, 2+\alpha)$ per $\alpha \leq 2$.

### Trovare l’insieme di tutte le soluzioni ottime del problema duale

- **Caso 1:** la soluzione ottima primale individuata dall'algoritmo è non degenere.

$\overline{y}$ è l'unica soluzione ottima del problema duale

## Condizioni agli scarti complementari

Affinché $\overline{x}$ e $\overline{y}$ siano soluzioni ottime, rispettivamente primale e duale, devono soddisfare le condizioni degli scarti complementari

$$ \overline{y_i}(b_i - A_i \overline{x}) = 0 $$

Quindi ovviamente se $y_i=0$ è inutile fare conti, le condizioni sono verificate. Dove $y_i \neq 0$ si verifica che $(b_i - A_ix)=0$. Ovvero i vincoli primali a cui corrispondono variabili
duali che hanno valore positivo in $\overline{y}$ devono essere attivi in $\overline{x}$.

Affinché $\overline{x}$ sia ammissibile, i rimanenti vincoli devono essere soddisfatti comunque.

> **PROPOSIZIONE:** Una soluzione $\overline{y}$ ammissibile per (D) è ottima se e solo se esiste una soluzione $\overline{x}$ ammissibile per (P) complementare a $\overline{y}$, ovvero tale che $\overline{x}$ e $\overline{y}$ verificano le condizioni degli scarti complementari $\overline{y}(b - A \overline{x}) = 0$

**NOTA** Ovviamente il problema potrebbe essere posto anche al contrario. Ci vengono dati $(P), (D)$ e una soluzione $\overline{x}$ e tramite le condizioni degli s.c, devo verificare se è ottima per $(P)$. In caso affermativo trovo quelle duali ottime.

Quindi calcolo $I(\overline{x})$. Se dovesse valere ad esempio $I(\overline{x})= \lbrace 1,2\rbrace$ allora una soluzione duale in $s.c$ con $\overline{x}$ deve essere della forma $(y_1, y_2, 0 ,0, ..., 0)$ Allora risolvo il duale ristretto. Ovvero il sistema duale dove però pongo a zero tutte le variabili con indice diverso da 1 e 2. Spesso e volentieri ci saranno più variabili che righe del sistema, quindi vuol dire che ci sono infinite soluzioni. In questo caso pongo una variabile uguale ad $\alpha$ e scrivo le altre in funzione di questa.

In questo modo ho trovato un insieme di soluzioni infinito. Per essere valito devono valere i vincoli del duale. In questo modo do delle condizioni ad $\alpha$ e posso definire un insieme di soluzioni duali ottime in funzioni di $\alpha$. Questo insieme costituisce tutte e sole le soluzioni ottime di $(D)$

### Soluzioni di crescita ammissibili

Considero $(P), (D)$ con rispettivamente soluzioni primale e duale $\overline{x}, \overline{y}$.

Sia $I(\overline{x}) = \lbrace i\rbrace$. Di conseguenza, una soluzione duale
y che formi con $\overline{x}$ una coppia di soluzioni complementari deve avere tutte le componenti di indice diverso da $i$ uguali a zero. Se questo non accade segue che $\overline{x}$ non è una soluzione ottima e ammette pertanto direzioni ammissibili di crescita. L’insieme di tali direzioni è costituito da tutte le soluzioni del sistema:

$$
(PR):\quad \begin{cases}
    A_i ~  \xi \leq 0 \\
    c ~ \xi >0 \\
\end{cases}
$$

Che diventa un sistema con variabili $\xi_i$. Si risolve e si trove una soluzione ammissibile di crescita per $\overline{x}$

## Simplesso Duale Algebrico

Data una base $B=\lbrace i,j\rbrace$

- Calcolare $A_B$
- Calcolare $A_B^{-1}$
- **Soluzione di base primale**: $\overline{x} =  A_B^{-1} b_B$
  - _Ammissibile_: soddisfa tutti i vincoli in base e non
  - _Non ammissibile_: esiste un vincolo non soddisfatto
  - _Degenere_: $I(\overline{x}) =\lbrace i,j,k\rbrace$ con $k \notin B$
  - _Non degenere_: $I(\overline{x}) =\lbrace i,j\rbrace$
- **Soluzione di base duale**: $\overline{y_B} = c A_B^{-1}$
  - _Ammissibile_: $y_i, y_j \geq 0$
  - _Non ammissibile_: $y_i\leq 0$ oppure $y_j \leq 0$
  - _Degenere_: $y_i=0$ oppure $y_j=0$
  - _Non degenere_: $y_i,y_j \neq 0$
- Calcolo $A_N \overline{x}$
- Calcolo $b_N$

Sia $A_N \overline{x}$ che $b_N$ sono dei vettori colonna con lo stesso numero di elementi. Vanno confrontati e devo vedere se $A_n\overline{x} \leq b_n$ per ogni $n \in N$. Ad esempio

$$
A_N \overline{x} = \begin{bmatrix}
0 \\
4 \\
-4
\end{bmatrix}

\qquad \begin{matrix}
\leq \\
\nleq \\
\leq
\end{matrix}

\qquad b_N= \begin{bmatrix}
2 \\
-2 \\
-2
\end{bmatrix}
$$

- Pongo $k = \min \lbrace i\in N ~ : ~ A_i \overline{x} > b_i\rbrace$
- Calcolo la direzione di crescita $\eta_B = A_k A_B^{-1}$ che sarà quindi un vettore riga di dimensione due.
- Pongo $\overline{\theta} = \min \lbrace \overline{y_i}/\eta_i ~ : ~ i \in B, ~ \eta_i >0\rbrace$
- Infine $h = \min \lbrace i \in B ~ : ~ \eta_i >0, ~ \overline{\theta} = \overline{y_i}/\eta_i\rbrace$

**CAMBIO BASE** $B =  \lbrace i,j\rbrace \setminus \lbrace h\rbrace \cup \lbrace k\rbrace$

Itero fino a quanto la base prima non è ammissibile, ovvero quando
$$ A_N \overline{x} \leq b_N $$
Quindi la soluzione duale trovata all'ultima iterazione sarà ottima

### Quando la soluzione primale è unica?

Se la soluzione ottima duale è non degenere allora $\overline{x}$ è l'unica soluzione ottima primale.

### Soluzione duale non unica?

Se la soluzione ottima primale è degenere, _è possibile_ che esitano soluzioni ottime duali alternative

# ESERCIZIO 2

## ALBERO DEI CAMMINI MINIMI CON PESI POSITIVI

Devo distinguere due casi:

- **Contiene un ciclo**
- **Non contiene un ciclo**

### Contiene un ciclo: SPT.S

L’algoritmo più conveniente dal punto di vista della complessità computazionale in tempo, tra quelli studiati, è l’algoritmo `SPT.S`, che ha complessità in tempo $O(n^2)$ nel caso in cui la coda di priorità $Q$ sia implementata come una lista.

- Calcolo $M = (n-1)c_{\max} + 1$
- Faccio la classica tabella `|it | u | p(1) | ... | p(n) | d(1) | ... | d(n) | Q |`
- Inizializzo partendo dalla radice e collegando tutti i restanti nodi con archi fittizi a distanza $M$
- Aggiungo tutti i nodi della stella uscente della radice alla coda $Q$
- Aggiungo gli archi reali di questi nodi e aggiorno la tabella

Appena la coda è vuota, disegno l'albero dei cammini minimi

![](https://i.imgur.com/5e5K3W0.png)

## ALBERO DEI CAMMINI MINIMI CON PESI NEGATIVI

Devo distinguere due casi:

- **Contiene un ciclo**
- **Non contiene un ciclo**

### Grafo aciclico: SPT.Acyclic

Per esseri sicuri che sia aciclico, dobbiamo controllare se è numerato, altrimenti rinominarlo. Un grafo per essere nominato deve rispettare la condizione $\forall (i,j) \quad i<j$. Non è detto che questa numerazione sia unica!

L’algoritmo più conveniente dal punto di vista della complessità computazionale in tempo risulta quindi essere `SPT.Acyclic`, che ha complessità in tempo $O(m)$ (anche in presenza di archi di costo negativo). Nello svolgimento si fa riferimento alla nuova numerazione dei nodi. Inoltre, non viene riportato $Q$ in quanto non utilizzato da `SPT.Acyclic`

- Calcolo $M = (n-1)c_{\max} + 1$
- Faccio lo stesso ragionamento di prima

Una volta finita la tabella scrivo l'albero dei cammini minimi. Una volta disegnato, sostituisco i nodi con quelli originali prima della rinumerazione. Ecco un esempio:

![](https://i.imgur.com/NSCOL0a.png)

### Grafo ciclico: SPT.L

L’algoritmo più conveniente dal punto di vista della complessità computazionale in tempo è `SPT.L` in cui `Q` è implementato come una coda, ovvero l’algoritmo di Bellman, che ha complessità in tempo $O(mn)$.

- Calcolo $M = (n-1)c_{\max} + 1$
- Faccio lo stesso ragionamento di prima

![](https://i.imgur.com/ds7CRLI.png)

---

### Le condizioni di Bellman

T è un albero dei cammini minimi di radice $r$ se e solo se d soddisfa le condizioni di Bellman, ovvero
$$d(i) + c_{ij} \geq d(j)$$
per ogni arco $(i, j)$. Poiché gli archi in T verificano tali condizioni in forma di uguaglianza, è sufficiente verificarle per gli archi non in T

- Gli archi dell'albero devono soddisfare le condizioni di bellman come uguaglianze

- Prendo ogni altro arco non nell'albero e controllo Bellman.
  - Nessuna è verificata con uguaglianza:
    - Se anche un solo arco non soddisfa Bellman, allora l'albero T non è unico
  - Se sono uguaglianze _potrebbe_ non essere unico, devo controllare a mano se può far parte di un albero dei cammini minimi (se genera un ciclo, si esclude subito)

**PROPRIETÀ:** Si consideri il problema dell’albero dei cammini minimi di radice r su un generico grafo orientato $G = (N, A)$. Si dimostri che nessun vettore di etichette può soddisfare le condizioni di Bellman qualora nel grafo sia presente un ciclo orientato di costo negativo.

## FLUSSO DI COSTO MINIMO

Considero un grafo di questo tipo

![](https://i.imgur.com/nh45P70.png)

Dove ci viene dato un flusso iniziale di costo $cx$

Devo eseguire delle iterazioni

- Dentro questo grafo cerco un ciclo ammissibile:
  - In direzione positiva per ogni arco $(i,j)$ deve valere $u_{ij}>x_{ij}$ altrimenti non posso percorrerlo
  - In direzione negativa per ogni arco $(i,j)$ deve valere $x_{ij} >0$
  - La somma dei costi deve sempre essere negativa

- Una volta trovato questo grafo devo calcolare
  - $\theta$, per ogni arco dentro il ciclo considerato se è percorso in verso positivo prendo il valore $u_{ij} - x_{ij}$. Se è percorso in verso negativo considero solo $x_{ij}$. Pongo $\theta$ come il minimo di tutti questi
  - $c(C)$, la somma di tutti i costi $c_{ij}$. Presi positivi nel caso di archi percorsi positivamente, presi negativi in caso di archi per corsi al contrario.
  - Aggiorno $cx$ come $cx= cx + \theta \cdot c(C)$

Itero questo algoritmo fino a non avere più cicli con costo totale negativo.

Prendo ora l'albero dei cammini minimi di radice fittizia relativo al grafo residuo relativo all'ultimo flusso individuato. Tale albero è ottimo se le etichette associate ai nodi soddisfano le condizioni di Bellman. L’esistenza di un albero dei cammini minimi dimostra che non esistono cicli orientati di costo negativo nel grafo residuo, ovvero non esistono cicli aumentanti di costo negativo rispetto all’ultimo flusso determinato x, che è quindi un flusso di costo minimo

## FLUSSO DI COSTO MASSIMO [SOLO 1 VALORE]

![](https://i.imgur.com/XmjhFZQ.png)

Si ha un grafo come quell sopra, viene assegnato un nodo di partenza ed un **nodo** di **arrivo**. Si parte con tutti i valori di $x_{ij} =0$ e con flusso nullo $v=0$

- Partendo dal nodo di radice, si cerca il cammino più breve per il nodo di arrivo. Una volta trovato, si ridisegna il grafo evidenziando questo cammino. Se ad esempio ha richiesto 2 passi, allora si tracciano anche gli altri possibili cammini che si potevano ottenere dal nodo radice, troncandoli dopo 2 passi.
- Calcolare $\theta(P,x)$ come il minimo dei pesi dei cammini, semplice.
- Si calcola $v$ aggiungendo (si parte da 0) i valori di $\theta$ ottenuti ad ogni passaggio
- Si ridisegna il grafo tracciando solo il cammino evidenziato e dando ad ogni arco il peso di $\theta$.
- Aggiornare il grafo iniziale coi nuovi valori di $\theta$

Si ripete questo passaggio (di norma 3 volte, però non è una regola, solo statistica) finché non esistono più cammini aumentati

![](https://i.imgur.com/UYu2FK9.png)

**Taglio**: Dato un flusso ammissibile, se non esistono cammini aumentanti da $s$ a $t$ allora esiste un taglio $(N_s, N_t)$ tale che

- $x_{ij} = x_{ij} \qquad \forall ~ (i,j) \in A^+(N_s, N_t)$
- $x_{ij} = 0 \qquad~~ \forall ~ (i,j) \in A^-(N_s, N_t)$

Dato un taglio e un flusso ammissibile allora definisco il **flusso che attraversa il taglio** come:
$$ x(N*s,N_t) = \sum*{(i,j)\in A^+(N*s,N_t)} x*{ij} - \sum*{(i,j)\in A^-(N_s,N_t)} x*{ij} $$
Mentre definiscono come la capacità del taglio:
$$ u(N*s,N_t) = \sum*{(i,j)\in A^+(N*s,N_t)} u*{ij} $$
Per ogni flusso ammissibile $x$ di valore $v$ e per ogni taglio $(N_s,N_t)$ allora vale
$$ v = x(N_s,N_t) \leq u(N_s,N_t) $$

## FLUSSO DI COSTO MASSIMO [2 VALORI]

![](https://i.imgur.com/D5kh17I.png)

Abbiamo un grafo con un nodo di partenza, un nodo di arrivo e un valore di flusso $v$ dato.

- Partendo dal nodo di partenza, visito gli altri nodi in ordine di stella uscente (ordine numerico semplicissimo)
- Individuo un cammino dal nodo di partenza al nodo di arrivo seguendo l'ordine detto sopra, stando sempre attento di poterlo fare. Per poter percorrere un arco in senso positivo, $u_{ij}$ deve essere maggiore stretto di $x_{ij}$. In senso negativo basta che $x_{ij} >0$
- Una volta trovato il cammino, disegno il grafo evidenziandolo
- Calcolo $\theta(P,x)$ è il minimo tra i valori, per ogni cammino, $u_{ij} - x_{ij}$
- Poi ridisegno il grafo completo di ogni cammino dove aggiorno i valori $x_{ij}$ per tutti gli archi attraversati dal cammino segnato nell'iterazione. Per aggiornarli basta aggiungere a $x_{ij}$ il valore di $theta$
- Si aggiorna $v$ aggiungendo il valore di $\theta$

Si ripetono questi passaggi fino a che non si possono fare più cammini aumentati, si fa un taglio e si procede come sempre

**È possibile aumentare il valore del flusso massimo aumentando la capacità di un arco?**

- Se esistono due tagli di capacità minima, NO.
- Se esiste un solo taglio di capacita minima, cercarlo.

![](https://i.imgur.com/hSxHnU5.png)

# ESERCIZIO 3

## TSP

Di norma viene chiesto

> Si risolva l’istanza di TSP in figura mediante un algoritmo di B&B che usa MS1T come rilassamento, nessuna euristica, ed effettua il branching selezionando il nodo con il più piccolo valore r > 2 di lati dell’MS1T in esso incidenti (a parità di tale valore, quello con indice minimo) e creando r(r - 1)/2 figli corrispondenti a tutti i modi possibili per fissare a zero la variabile corrispondente a r - 2 di tali lati. Si visiti l’albero delle decisioni in modo breadth-first, ossia si implementi Q come una coda. Per ogni nodo dell’albero si riportino la soluzione ottenuta dal rilassamento con la corrispondente valutazione inferiore. Si indichi inoltre se, e come, viene effettuato il branching, o se il nodo viene chiuso e perché.

- Indichiamo con la valutazione inferiore ottenuta ad ogni nodo e con z la migliore delle valutazioni superiori determinate (inizialmente z = +∞). La coda Q viene inizializzata inserendovi il solo nodo radice dell’albero delle decisioni, corrispondente a non aver fissato alcuna variabile.

**INIZIALIZZAZIONE:** Pongo $z=+\infty$ e $Q(\lbrace P\rbrace)$. E scrivo "invoco il rilassamento: 1-albero di copertura

- Creo un albero dove inserisco $n-1$ archi in ordine crescente di costi. Una volta trovato l'albero con gli $n-1$ alberi di costo minimo, aggiungo un altro arco (sempre in ordine di costo). Questo arco va disegnato di un colore diverso e non potrà essere utilizzato nel passaggio successivo (a meno di essere inserito sempre di un colore differente come n-esimo arco)

- Scrivo il lowerbound di z sottosegnato come somma di tutti gli $n$ archi aggiunti fino ad ora

Come capisco se è una soluzione ammissibile? Se esiste un nodo sul quale incidono più di 2 archi, allora non è ammissibile perchè non può essere un ciclo hamiltoniano.

**BRANCHING** Visto che non è hamiltoniamo, devo fare il branching. Considero tutti i nodi che hanno più di 3 archi incidenti ed effettuo il branching su quello più piccolo (di norma il testo lo richiede)

- Disegno un albero e metto come nodo radice $P$ e accanto scrivo il valore di z sottosegnato trovato prima. Da questo nodo, escono tanti figli quanti erano gli archi incidenti del nodo scelto prima. Disegno quindi questi (facciamo ad esempio 3) 3 figli, che chiamo $P_1. P_2, P_3$. Allora aggiungo alla coda $Q = \lbrace P_1, P_2, P_3\rbrace$.

- Ognuno di questi figli corrisponde ad uno dei 3 archi incidenti (li scelgo casualmente). Per ogni figlio va messo uno dei 3 archi uguale a zero.

Adesso devo iterare 3 volte. Devo creare come prima l'albero con gli $n-1$ archi di costo minimo (+ quello extra) ma questa volta non devo considerare l'arco in questione.

Ovviamente ad ogni iterazione, rimuovo l'elemento visitato dalla coda.

**CONDIZIONI DEL BRANCHING:**

- Se l'albero ottenuto ha un nodo dove incide un solo arco, allora non può esiste un ciclo hamiltoniano. Si scrive _chiudo per inammissibilità_

- Alla prima iterazione dove in ogni nodo incidono esattamente due nodi, calcolo z sotto segnato e vedo quanto viene. Poiché si tratta di un ciclo Hamiltoniano, e z sotto segnato è minore di z (era +∞), si pone z = al valore appena trovato. Inoltre il nodo viene _chiuso per ottimalità_

- Se ad una iterazione dovessi trovare uno z sotto segnato maggiore di z, allora dico che _il nodo viene chiuso dalla valutazione inferiore_.

Se in tutte le iterazioni non ho incontrato neanche un albero con nodi che avessero più di 2 archi incidenti, la coda è vuota e l'algoritmo termina restituendo la soluzione ottima z

### Calcolare il GAP dove necessario

Può succedere che durante il branching si crei un albero dove un nodo ha 3 archi incidenti. In quel caso si dovrebbe procedere nuovamente col branching, ma gli esercizi chiedono sempre di _esplorare solamente i primi due livelli dell’albero delle decisioni (la radice conta come un livello). Se ciò non è sufficiente a
risolvere il problema, si indichi il gap relativo ottenuto al momento dell’interruzione dell’algoritmo, giustificando la risposta._

Se dovesse succedere bisogna:

- Scrivere: _Poiché Q non è vuota, l’algoritmo viene interrotto anticipatamente. L’analisi dell’algoritmo di Branch and Bound assicura che_
  $$ \min \big\lbrace z, ~ \min \lbrace z(P')~:~P' \in Q'\rbrace \big\rbrace $$
  è una valutazione inferiore globale, dove $Q'$ è l'insieme dei predecessori immediati dei nodi in $Q$.

- Si prende l'istanza a cui si è creato il branching, e si vede quale era il suo z sottosegnato. Se ad esempio vale che z sotto segnato è 9 e z =10 allora il GAP è $(10-9)/9$

## PLI

Dipende tutto dalla situazione, non si possono dare delle regole. I passi da seguire sono questi

- Scrivere prima tutti i dati con calma

**VINCOLI E VARIABILI DA USARE**

- Variabili decisionali (bool)
- Variabili di assegnamento
- Vincoli di capacità
- Vincoli di equilibrio
- Vincoli di conservazione del flusso (_BS e FS..._)

È un problema o di massimo o di minimo? Basarsi su quello. La funzione che lo descrive si chiama funzione obiettivo

- E utile usare delle variabili "molto grandi" $M$ per rispettare certe condizioni

- Nel caso di flusso minimo può con radice e arrivo, bisogna inserire vincoli di conservazione di flusso, propri del modello di cammino minimo indicato nel suggerimento: poichè le variabili di flusso sono binarie, tali vincoli individuano un cammino orientato in G da s a t

  $$
  \sum_{(j,i) \in BS(i)} x_{ji} - \sum_{(i,j) \in FS(i)} x_{ij} =
  \begin{cases}
    -1 && i=s \\
    1 && i=t \\
    0 && \text{altrimenti}
  \end{cases}
  $$

  Se $x_{ij}$ non fosse binaria ma rappresentasse ad esempio una quantità di flusso inviata, sostituiamo $1,-1$ con $v,-v$ rispettivamente

- Se si sta facendo un problema di flusso con $x_{i,j}, u_{i,j}$ non usare la sommatoria nel vincolo di capacita

- In un problema di flusso dove viene imposto che per ogni nodo venga installato un dispositivo, dato $y_i, x_{ij}$ delle variabili binare (non per forza per x) che indicano rispettivamente se si installa o meno un dispositivo in $i$ e se la quantità di flusso passata in un arco. Bisogna scrivere
  $$ y*i = \sum*{(j,i) \in BS(i)} x\_{ji} $$
