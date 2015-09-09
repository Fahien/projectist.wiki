<h1>Storage Options</h1>

  <p>Android fornisce varie opzioni per il salvataggio dei dati. La scelta di quale utilizzare dipende da bisogni specifici come la privatezza, la condivisione con altre applicazioni e quanto spazio è richiesto.</p>

  <h2 id="sigil_toc_id_14">Shared Preferences</h2>

  <p>La classe <b>SharedPreferences</b> fornisce un framework per il salvataggio e il caricamento di coppie chiave-volore di tipi di dati primitivi (boolean, float, int, long e String). Questi dati persisteranno nell'intera sessione utente (anche nel caso in cui l'applicazione venga terminata).</p>

  <p>Per ottenerne un'istanza si utilizza uno di questi due metodi dell'Activity:</p>

  <ul>
    <li><b>getSharedPreferences()</b>: nel caso servano più file di preference identificate da un nome, specificato come primo parametro;</li>
    <li><b>getPreferences()</b>: nel caso serva solo un file per le preferenze.</li>
  </ul>

  <p>Per scrivere dei valori bisogna invocare il metodo <b>edit()</b> per ottenere uno <b>SharedPreferences.Editor</b>, aggiungere i valori attraverso i metodi <b>put..</b> (putBoolean(), putString(), ...) e fare il commit dei nuovi valori invocando il metodo <b>commit()</b>.</p>

  <p>Ad esempio: preferences.edit().putBoolean("silentMode", silentMode).commit();</p>

  <p>Per leggere i valori, basta invocare i metodi <b>get..</b> (getBoolean(), getString(), ...)</p>

  <p>Ad esempio: preferences.getBoolean("silentMode", false);</p>

  <h2 id="sigil_toc_id_15">Internal Storage</h2>

  <p>È possibile salvare i dati direttamente nella memoria interna. Di default, i file salvati nella memoria interna sono privati, accessibili solo dalla propria applicazione. Alla disinstallazione dell'applicazione, vengono rimossi anche questi files.</p>

  <p>Per l'utilizzo, invocare il metodo <b>openFileOutput()</b> con il nome del file e la modalità operativa, per ottenere un <b>FileOutputStream</b>. Scrivere sul file con <b>write()</b> e chiudere lo stream con <b>close()</b>.</p>

  <p>Ad esempio: FileOutputStream fos = openFileOutput("nomefile", Context.MODE_PRIVATE);<br />
  fos.wrote("hellofile".getBytes());<br />
  fos.close();</p>

  <h2 id="sigil_toc_id_16">External Storage</h2>

  <p>Ogni dispositivo Android ha a disposizione una memoria esterna che si può utilizzare per salvare files. Può essere rimovibile o no. I file salvati sulla memoria esterna sono pubblici e modificabili dall'utente.</p>

  <p>Per poter leggere o scrivere sulla memoria esterna, la propria pplicazione deve avere i permessi <b>READ_EXTERNAL_STORAGE</b> o <b>WRITE_EXTERNAL_STORAGE</b>.</p>

  <h2 id="sigil_toc_id_17">Databases</h2>

  <p>Android fornisce supporto completo per databases <b>SQLite</b>. Ogni database creato sarà accessibile tramite il nome da ogni classe dell'applicazione, ma non dall'esterno.</p>

  <p>Il metodo raccomandato per la creazione di un nuovo database SQLite è la creazione di una sottoclasse di <b>SQLiteOpenHelper</b> e l'override del metodo <b>onCreate()</b>, nel quale è possibile eseguire comandi SQLite per la creazione delle tabelle del database.</p>

  <p>Per leggere e scrivere nel database, si usano <b>getWritableDatabase()</b> e <b>getReadableDatabase()</b> che restituiscono un oggetto <b>SQLiteDatabase</b>.</p>

  <p>Le query si fanno attraverso il metodo <b>SQLiteDatabase.query()</b> che accetta vari parametri, come la tabella da interrogare, proiezione, selezione, colonne, raggruppamento e altro.</p>

  <p>Ogni query SQLite restituisce un <b>Cursor</b> che punta alle righe restituite dalla query. Si tratta del meccanismo attraverso il quale navigare nel risultato della query per leggere righe e colonne.</p>

  <h2 id="sigil_toc_id_18">Network Connection</h2>

  <p>È altresì possibile salvare e caricare i dati dai propri web services usando la rete. Per queste operazioni, si usano le classe all'interno dei package <b>java.net.*</b> e <b>android.net.*</b>.</p>