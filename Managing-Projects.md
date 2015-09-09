  <h1>Managing Projects</h1>
  <p>L'Android Software Development Kit richiede che il progetto segua una specifica struttura per essere compilato e impacchettato correttamente.</p>
  <p>Il modulo è un primo livello di contenitore all'interno di un progetto. Esso incapsula specifici file di codice sorgente e risorse. Vi sono vari tipi di moduli:</p>
  <ul>
    <li><b>Android application modules</b>: contenitore per il codice, file di risorse, impostazioni. Questo viene trasformato nel file .apk che viene installato nei dispositivi;</li>
    <li><b>Test modules</b>: contenitore dei test. In genere il modulo androidTest contiene i test JUnit;</li>
    <li><b>Library modules</b>: contengono codice condiviso da altri progetti. Durante la compilazione vengono inseriti nell'.apk;</li>
    <li><b>App engine modules</b>: android studio permette l'aggiunta di un cloud backend per la propria applicazione in modo agevole.</li>
  </ul>
  <h2 id="sigil_toc_id_1">Project Files</h2>
  <p>Files e cartelle per le impostazioni del progetto: .idea, app, build, gradle, .gitignore, build.gradle, gradle.properties, gradlew, gradlew.bat, local.properties, .iml, settings.gradle</p>
  <dl>
    <dt><code>build/</code></dt>
    <dd>Contiene le builds dell'applicazione.</dd>
    <dt><code>libs/</code></dt>
    <dd>Contiene librerie private.</dd>
    <dt><code>src/</code></dt>
    <dd>Contiene il codice sorgente.</dd>
    <dd>
      <dl>
        <dt><code>androidTest/</code></dt>
        <dd>Contiene la strumentazione per i test.</dd>
        <dt><code>main/java/com.project.app</code></dt>
        <dd>Contiene codice java come le activities.</dd>
        <dt><code>main/assets/</code></dt>
        <dd>Contenitore utile per game assets.</dd>
        <dt><code>main/res/</code></dt>
        <dd>
          Contiene le risorse dell'applicazione come drawables, layout, stringhe
          <dl>
            <dt><code>anim/</code></dt>
            <dd>File XML compilati in animation objects.</dd>
            <dt><code>color/</code></dt>
            <dd>Files XML che descrivono colori.</dd>
            <dt><code>drawable/</code></dt>
            <dd>Files bitmap (PNG, JPEG, or GIF), 9-Patch, e XML &nbsp;che descrivono forme Drawables.</dd>
            <dt><code>mipmap/</code></dt>
            <dd>Icone launcher icons.</dd>
            <dt><code>layout/</code></dt>
            <dd>Files XML compilati in layouts.</dd>
            <dt><code>menu/</code></dt>
            <dd>Files XML per la definizione dei menu.</dd>
            <dt><code>raw/</code></dt>
            <dd>Per asset arbitrari. Utile per&nbsp;MP3 oppure Ogg.</dd>
            <dt><code>values/</code></dt>
            <dd>Files XML che definiscono valori.</dd>
            <dt><code>xml/</code></dt>
            <dd>Altri file xml.</dd>
          </dl>
        </dd>
        <dt><code>AndroidManifest.xml</code></dt>
        <dd>File di controllo che descrive la natura dell'applicazione ed ogni sua componente.</dd>
      </dl>
    </dd>
    <dt><code>.gitignore/</code></dt>
    <dd>Specifica i file che devono essere ignorati da git.</dd>
    <dt><code>app.iml/</code></dt>
    <dd>Modulo IntelliJ IDEA.</dd>
    <dt><code>build.gradle</code></dt>
    <dd>Proprietà customizzabili per il sistema di build.</dd>
    <dt><code>proguard-rules.pro</code></dt>
    <dd>ProGuard settings file.&nbsp;</dd>
  </dl>
