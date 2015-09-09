 <h1>Ciclo di vita di un'Activity</h1>

  <p>Gestire il ciclo di vita delle attività implementando i metodi di callback è cruciale per lo sviluppo di una applicazione robusta e flessibile.</p>

  <p>Un'attività può essere in tre stati:</p>

  <ul>
    <li><b>Resumed</b>: l'attività è mostrata a schermo è ha il focus dell'utente (tale stato è chiamato anche <i>running</i>);</li>
    <li><b>Paused</b>: un'altra attività è mostrata e ha il focus, ma quella in pausa è ancora visibile. In questo stato può essere chiusa dal sistema in casi di poca memoria disponibile.</li>
    <li><b>Stopped</b>: l'attività è completamente oscurata da un'altra attività. È comunque ancora viva, ma può essere chiusa dal sistema nel caso servisse memoria.</li>
  </ul>

  <p><img alt="activitylifecycle" src="http://developer.android.com/images/activity_lifecycle.png" /></p>

  <h2 id="sigil_toc_id_10">Salvare lo stato di un'Activity</h2>

  <p>Quando un'activity viene messa in pausa o fermata, lo stato viene conservato, ovvero l'istanza continua a risiedere nella memoria.</p>

  <p>Quando il sistema distrugge l'activity per recuperare memoria, l'istanza viene distrutta, quindi il sistema non può ripristinarne lo stato. Invece, deve ricreare l'istanza dell'Activity, qualora l'utente ritorni sui suoi passi. L'utente non sa che il sistema ha distrutto l'activity e l'ha ricreata, quindi si aspetta di ritrovarla così come l'aveva lasciata. In queste situazioni, le informazioni sullo stato dell'activity vengono preservate implementando il callback method <b>onSaveInstanceState()</b>.</p>

  <p>Il sistema invoca questo metodo prima di rendere l'activity passibile di distruzione. Come parametro abbiamo un Bundle, nel quale vengono salvate le informazioni sotto forma di coppie chiave-valore, usando metodi come puString() e putInt(). Quindi, quando il sistema termina il processo dell'applicazione e l'utente torna a quest'activity, il sistema ricrea l'activity e passa l'oggetto Bundle al metodo onCreate() e onRestoreInstanceState(). Da questi due metodi, si possono estrarre le informazioni sullo stato salvate precedentemente. Se non ci sono informazioni e ripristinare, il Bundle passato è null.</p>

  <h2 id="sigil_toc_id_11">Back Stack</h2>

  <p>Le activities sono memorizzate in uno stack, ovvero il <b>back stack</b>, nell'ordine di apertura delle activities.</p>

  <p>Quando l'activity corrente dà via ad un'altra activity, la nuova viene inserita in cima allo stack e ottiene il focus. L'attività precedente rimane nello stack, ma è ferma. Quando l'utente preme il pulsante <b>Back</b>, l'activity corrente viene rimossa dalla cima dello stack (quindi terminata) e l'activity precedente riprende. Questo stack opera quindi secondo il paradigma <i>last in, first out</i>.</p>