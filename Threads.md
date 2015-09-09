<h1>Threads</h1>

  <p>Quando un'applicazione viene lanciata, il sistema crea un thread di esecuzione per l'applicazione, chiamato <b>main</b>. Tale thread è molto importante, poiché ha il compito di gestire gli eventi dell'interfaccia utente. Per questo motivo è a volte chiamato UI thread.</p>

  <p>Bisogna notare che l'Android UI toolkit non è thread-safe, quindi è necessario evitare di manipolare l'interfaccia utente da un worker thread. Tutte le modifiche alla UI devono avvenire all'interno del main thread.</p>

  <h2 id="sigil_toc_id_12">Worker threads</h2>

  <p>Per non bloccare il main thread, nel caso di operazioni non istantanee, si deve utilizzare un thread differente.</p>

  <p>Per l'acceso agli elementi visivi del main thread da parte degli altri thread, Android fornisce dei metodi appropriati:</p>

  <ul>
    <li>Activity.runOnUiThread(Runnable)</li>
    <li>View.post(Runnable)</li>
    <li>View.postDelayed(Runnable, long)</li>
    <li>AsyncTask.onPostExecute(&lt;T&gt; result)</li>
  </ul>

  <h3 id="sigil_toc_id_13">AsyncTask</h3>

  <p>La classe AsyncTask, semplifica l'esecuzione di worker threads che hanno bisogno di interagire con la UI, permettendo di lavorare in modo asincrono sull'interfaccia utente. Essenzialmente, effettua le operazioni bloccanti in un worker thread e pubblica i risultati nel main thread.</p>

  <p>Per il corretto utilizzo, bisogna estendere questa classe e implementare il medodo di callback <b>doInBackground()</b>, che viene eseguito in una pool di background threads. Per aggiornare l'UI, bisogna implementare <b>onPostExecute()</b>, che riceve il risultato del metodo doInBackground() e viene eseguito nel main thread consentendoci di aggiornare l'UI. A questo punto basta chiamare il metodo <b>execute()</b> dal main thread per eseguire l'AsyncTask.</p>

  <p>Altri metodi:</p>
  <ul>
    <li><b>onPreExecute()</b>: viene eseguito nel main thread prima di doInBackgorund();</li>
    <li><b>publishProgress()</b>: può essere invocato da doInBackground() per pubblicare aggiornamenti nel main thread mentre la computazione continua. Ogni chiamata a questo metodo innesca l'esecuzione di onProgressUpdate() nel main thread;</li>
    <li><b>onProgressUpdate()</b>: viene eseguito nel main thread dopo l'invocazione di publishProgress().</li>
    <li><b>onPostExecute()</b>: viene eseguito nel main thread dopo doInBackground().</li>
  </ul>