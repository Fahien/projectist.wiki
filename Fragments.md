 <h1>Fragments</h1>

  <p>Un <b>Fragment</b> rappresenta una parte dell'interfaccia utente in un'<b>Activity</b>. Si possono combinare più frammenti in una singola attività per costruire dei pannelli multipli e si possono riutilizzare in diverse activity.</p>

  <p>Un frammento può sempre essere inserito in un'attività e il suo ciclo di vita è direttamente collegato all'atività che lo ospita. Ad ogni modo, mentre l'attività è in esecuzione, si possono manipolare i frammenti in modo indipendente, aggiungendoli o rimuovendoli.</p>

  <p>Quando si aggiunge un frammento nel layout di un'attività, questo risiede in una <b>ViewGroup</b> all'interno della <b>view hierarchy</b> dell'attività. Comunque, ogni frammento definisce il proprio layout.</p>

  <p>I frammenti servono principlamente al supporto di un'interfaccia utente più dinamica e flessibile su schermi larghi, come nei tablet. Dividendo il layout di un'attività in più frammenti, diventa più agevole la modifica della visuale dell'attività a tempo di esecuzione.</p>

  <p>Per esempio, un'applicazione di news può utilizzare un frammento per mostrare sulla sinistra una lista di articoli e un'altro frammento per visualizzare l'articolo sulla destra. Entrambi i frammenti appaiono in un sola attività, fianco a fianco, ed ogni frammento ha il proprio ciclo di vita. Quindi, invece di utilizzare un'attività per la lista di articoli e un'altra per la lettura dell'articolo, l'utente può selezionare l'articolo e leggerlo all'interno di una sola attività.</p>