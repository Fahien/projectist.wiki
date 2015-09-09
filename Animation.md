<h1>Animation</h1>

  <p>Il framework Android fornisce due sistemi di animazione: <b>property animation</b> e <b>view animation</b>. Entrambi i sistemi sono valide opzioni, ma property animation è in generale il metodo preferito. Esiste inoltre il sistema <b>drawable animation</b>, che permette il caricamente di drawable resources e mostrarle un frame dopo l'altro.</p>

  <h2 id="sigil_toc_id_19">Property Animation</h2>

  <p>Questo sistema permette l'animazione delle proprietà di qualunque oggetto, inclusi quelli non mostrati a schermo. È estendibile e permette di animare proprietà di tipi personalizzati.</p>

  <h3 id="sigil_toc_id_20">ObjectAnimator</h3>

  <p>ObjectAnimator anim = ObjectAnimator.ofFloat(foo, "alpha", 0f, 1f);<br />
  anim.setDuration(1000);<br />
  anim.start();</p>

  <h2 id="sigil_toc_id_21">View Animation</h2>

  <p>Questo sistema permette di effettuare una serie di semplici trasformazioni sul contenuto di un View object. (posizione, grandezza, rotazione, trasparenza).</p>

  <p>A definire l'animazione, è una sequenza di istruzioni che può essere sia in XML o in codice Java. È raccomandabile l'utilizzo del file XML per via della leggibilità, riusabilità.</p>

  <p>Tali istruzioni definiscono la trasformazione, quando e per quanto tempo deve avvenire. Le trasformazioni possono essere sequenziali o simultanee; ognuna prende un insieme di parametri specifici e un insieme di parametri comuni. Per far partire delle trasformazioni in modo simultaneo basta impostarne lo stesso start time. Per renderle sequenziali, calcolare lo start time più la durata della trasformazione precedente.</p>