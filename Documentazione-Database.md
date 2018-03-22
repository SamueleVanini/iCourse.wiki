Relazione | Descrizione | Attributi | Identificatore 
| ------------- | ------------- | ------------- | ------------- |
| Utenze | Utente generico | IdUtente<br>Username<br>Password<br>Nome<br> Cognome<br>IdClasse<br>DataDiNascita<br>Matricola<br>Mail<br>Telefono<br>IdFiglio | IdUtente |
| RuoloUtente | Associa ad ogni Utenze.IdUtente un Ruolo.IdRuolo | IdUtente<br>IdRuolo | IdUtente<br>IdRuolo |
| Ruoli | Ruolo degli utenti | IdRuolo<br>Nome | IdRuolo |
| RuoloPermesso | Associa ad ogni Ruolo.IdRuolo un Permesso.IdPermesso | IdRuolo<br>IdPermesso | IdRuolo<br>IdPermesso |
| Permessi | Permessi degli utenti | IdPermesso<br>Nome | IdPermesso |
| Classi | Tabella delle classi esistenti nell'anno corrente | IdClasse<br>Anno<br>Corso<br>Sezione | IdClasse |
| GestioneEventi | Associa ad Utenze.IdUtente un Eventi.IdEvento | IdEvento<br>IdInsegnante | IdEvento<br>IdInsegnante |
| Partecipanti | Per ogni evento specifica i partecipanti | IdPartecipante<br>IdEvento<br>IdLuogo<br>Data<br>OraInizio<br>IsPresente | IdEvento<br>IdPartecipante |
| Eventi | Informazioni basilari di ciascun evento | IdEvento<br>Descrizione<br>Nome<br>CodTelegram | IdEvento |
| MomentiEventi | Per ogni evento indica le date e i luoghi in cui si svolgera` | IdEvento<br>Luogo<br>Data<br>OraInizio<br>OraFine | IdEvento<br>Luogo<br>Data<br>OraInizio |
| Allegati | Tabella contenente gli eventuali Allegati.IdAllegato delle comunicazioni | IdAllegato<br>File | IdAllegato |


