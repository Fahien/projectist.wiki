<h1>Permessi</h1>

  <p>Per la protezione di dati critici e codice che può danneggiare l'esperienza utente sono imposte delle limitazioni. Un <b>permesso</b> garantisce l'accesso da parte di un'applicazione ad una parte di codice o di dati di un dispositivo. Ogni permesso è identificato da un'etichetta unica.</p>

  <p>Se un'applicazione necessita di una risorsa protetta, deve dichiararlo attraverso l'elemento <b>&lt;uses-permission&gt;</b> nel manifest. Quindi, nel momento dell'installazione, l'installer determinerà se garantire o no i permessi controllando l'autorità che ha firmato il certificato dell'applicazione, e in alcuni casi chiedendo direttamente all'utente. Se il permesso viene garantito, l'applicazione può utilizzare la risorsa protetta, altrimenti gli accessi a queste risorse semplicemente falliranno senza notificare l'utente.</p>

  <p>Un'applicazione può altresì proteggere le proprie componenti attraverso il meccanismo dei permessi.</p>