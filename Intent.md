<h1>Intent</h1>
  <p>Un Intent è un messaggio utilizzato per richiedere un'azione da un'altra componente. Vi sono 3 casi d'uso fondamentali:</p>
  <ul>
    <li>Avviare un'activity;</li>
    <li>Avviare un service;</li>
    <li>Consegnare un messaggio di broadcast.</li>
  </ul>
  <h2 id="sigil_toc_id_9">Tipi di Intent</h2>
  <p>Vi sono due tipi di intent:</p>
  <ul>
    <li><b>Intent espliciti</b>: specificano la componente da avviare tramite il nome (nome completo della classe). Si usa in genere per avviare una componente nella propria applicazione. Il sistema avvia immediatamente la componente specificata nell'Intent;</li>
    <li><b>Intent impliciti</b>: non specificano una componente, ma dichiarano un'azione generica da compiere che verrà gestita da una componente di un'altra applicazione. Il sistema cerca la componente appropriata da avviare confrontando il contenuto dell'intent agli <i>intent filters</i> dichiarati nel manifest delle altre applicazioni. Se più componenti sono compatibili, il sistema mostra una finestra per permettere all'utente di scegliere quale app utilizzare.</li>
  </ul>