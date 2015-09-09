<h1>Density Independence</h1>

  <p>La propria applicazione guadagna la <b>density independence</b> quando riesce a preservare la grandezza fisica (dal punto di vista dell'utente) degli elementi dell'UI quando vengono mostrati su schermi con densità differente.</p>

  <p>È importante mantenere la density independence perché, senza, gli elementi dall'UI apparirebbero più grandi su schermi low-density e più piccoli su schermi high-density. Questo potrebbe causare problemi al layout dell'applicazione e alla sua usabilità.</p>

  <p>Android permette di ottenere la density independence in due modi:</p>

  <ul>
    <li>Il sistema scala unità dp in maniera appropriata alla densità dello schermo attuale;</li>
    <li>Il sistema scala le drawable resources a grandezza appropriata in base alla densità dello schermo attuale.</li>
  </ul>

  <p>Nella maggior parte dei casi per assicurarci la density independence basta specificare le dimensioni in density-independent pixels, ovvero <b>dp</b> units, o wrap_content. Il sistema si occuperà di scalare tali elementi in base alla densità dello schermo attuale.</p>

  <p>Un <b>density-independent pixel</b> equivale a un normale pixel su uno schermo a 160 dpi (medium density). A tempo di esecuzione, il sistema gestisce le unità dp, scalandole in base alla densità dello schermo attuale. La formula è semplice <i>px = dp * (dpi / 160)</i>. Ad esempio, su uno schermo a 240 dpi, 1 dp equivale a 1.5 pixels. Bisogna sempre utilizzare unità dp quando si definisce l'UI della propria applicazione per assicurarsi una corretta visualizzazione su schermi con differente densità.</p>