 <h1>Layout</h1>
  <p>Un layout definisce la struttura visiva di una User Interface. Si può definire in due modi:</p>
  <ul>
    <li><b>Dichiarare gli elementi UI in XML</b>: Android fornisce un vocabilario XML che corrisponde alle classi della View.</li>
    <li><b>Istanziare gli elementi del layout runtime</b>: la propria applicazione può creare oggetti View e ViewGroup (manipolandone le proprietà) programmaticamente.</li>
  </ul>

  <p>Il framework Android ci dà la possibilità di utilizzare uno di questi due metodi o entrambi per la dichiarazione e la gestione dell'UI della nostra applicazione. Per esempio, possiamo dichiarare dei layout di default in XML, includendo gli elementi che appariranno a schermo e le loro proprietà, dopodiché aggiungere codice che possa modificare runtime lo stato degli oggetti sullo schermo.</p>

  <p>Il vantaggio nel dichiarare l'UI in XML è la <b>separarazione</b> della presentazione dell'applicazione dal codice che ne controlla il comportamento. La descrizione dell'UI è esterna al codice dell'applicazione, il che significa che si può modificare e riadattare senza la necessità di modificare il codice sorgente e ricompilarlo. Per esempio, si possono creare layouts XML per schermi di grandezza o orientamento differenti, o per lingue differenti. In più, dichiarare il layout in XML rende più semplice la visualizzazione della struttura dell'UI, quindi ne semplifica il <b>debugging</b>.</p>
  <p>La geometria di una view è quella di un rettangolo. Una view ha una posizione, espressa in una coppia di valori, <b>left</b> e <b>top</b>, e due dimensioni, espresse in <b>width</b> e <b>height</b>. L'unità di misura per la posizione e la dimensione è il pixel.</p>

  <p>Una view attualmente possiede comunque due coppie di width e height. La prima coppia si chiama <i>measured width</i> e <i>measured height</i>. Queste definiscono quando grande dev'essere la view all'interno del suo genitore.</p>

  <p>La seconda coppia è semplicemente <i>width</i> e <i>height</i>, oppure <i>drawing width</i> e <i>drawing height</i>. Queste definiscono l'attuale grandezza della view a schermo, a tempo di disegno.</p>

  <h2 id="sigil_toc_id_2">Drawing</h2>
  <p>Disegnare il layout è un processo composto di due fasi: fase di misurazione e fase di layout. La fase di misurazione è implementata in <b>measure(int, int)</b> ed è un traversal top-down dell'albero delle View in cui ogni View calcola la proprie dimensioni. La seconda fase avviene in <b>layout(int, int, int, int)</b>, anche questa top-down, in cui ogni genitore è responsabile del posizionamento di tutti i suoi figli usando le grandezze computate durante la fase di misurazione.</p>

  <h2 id="sigil_toc_id_3">Linear Layout</h2>
  <p>Si tratta di un ViewGroup che allinea i suoi figli orizzontalmente o verticalmente (android:orientation).</p>
  <h2 id="sigil_toc_id_4">Relative Layout</h2>

  <p>ViewGroup che mostra i figli in posizioni relative. La posizione di ogni view più essere specificata relativamente ai fratelli (left-of, below, ...) o relativamente al genitore (bottom, left, center, ...).</p>

  <h2 id="sigil_toc_id_5">List View</h2>
  <p>ViewGroup che mostra una lista scorrevole di elementi. Gli elementi della lista vengono inseriti in modo automatico utilizzando un Adapter, che prende il contenuto da una sorgente come un array o un database e converte ogni elemento in una view inserita nella lista.</p>

  <h2 id="sigil_toc_id_6">Grid View</h2>

  <p>ViewGroup che mostra degli elementi in una griglia scorrevole. Gli elementi vengono inseriti in modo automatico da un Adapter.</p>

  <h2 id="sigil_toc_id_7">AdapterView</h2>
  <p>Quando il contenuto del layout è dinamico o non predeterminato, si può usare una sottoclasse di <b>AdapterView</b> per popolare il layout con views a runtime. Una sottoclasse di AdapterView utilizza un Adapter per fissare dati al layout. Un Adapter si comporta come un mediatore tra la sorgente dati e il layout AdapterView: l'Adapter riceve i dati e converte ogni entry in una view che può essere aggiunta al layout AdapterView.</p>

  <p>Si può riempire un AdapterView, come una <b>ListView</b> o <b>GridView</b>, fissando all'istanza dell'AdapterView un Adapter, chequindi riceverà i dati da una sorgente esterna e creerà una View che rappresenta ogni data entry.</p>
  <p>Android fornisce alcune sottoclassi di Adapter che sono utili per differenti scopi:</p>
  <ul>
    <li>
      <b>ArrayAdapter</b>: si utilizza quando la sorgente dati è un array. Di default, ArrayAdapter crea una view per ogni elemento dell'array invocandone il metodo toString() e piazzandone il contenuto in una TextView.
      <p>ArrayAdapter&lt;String&gt; adapter = new ArrayAdapter&lt;&gt;(this, android.R.layout.simple_list_item1, myStringArray);</p>
      <p>ListView listView = (ListView) findViewById(R.id.listview);</p>
      <p>listView.setAdapter(adapter)</p>
    </li>
    <li><b>SimpleCursorAdapter</b>: si utilizza quando i dati provengono da un <b>Cursor</b>. Bisogna specificare un layout da utilizzare per ogni riga del Cursor e quali colonne debbano essere inserite in quale view del layout.</li>
  </ul>
  <h2 id="sigil_toc_id_8">Toasts</h2>

  <p>Un toast fornisce un semplice feedback a proposito di un'operazione in un piccolo popup. Occupa solo la quantità di spazio richiesta dal messaggio e l'activity corrente rimane visibile ed interattiva. Svaniscono automaticamente dopo un timeout.</p>
  <p>Si istanzia un Toast attraverso il metodo statico <b>Toast.makeText()</b> che prende tre parametri (context, messaggio e durata). Si mostra a schermo attraverso il metodo <b>show()</b>.</p>

  <p>Toast.makeText(context, "text", Toast.LENGTH_SHORT)</p>
  <p>Si può riposizionare attraverso il metodo <b>setGravity()</b> che accetta tre parametri (Gravity constant, x offset, y offset).</p>
  <p>toast.setGravity(Gravity.TOP|Gravity.LEFT, 0, 0);</p>

  <p>Si può creare un layout personalizzato per le notifiche toast. Basta creare il layout in XML e passarlo al toast tramite il metodo <b>setView(View)</b>.</p>