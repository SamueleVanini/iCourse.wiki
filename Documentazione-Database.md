Relazione | Descrizione | Attributi | Identificatore 
| ------------- | ------------- | ------------- | ------------- |
| Utenze | Utente generico | IdUtente<br>Username<br>Password<br>Nome<br> Cognome<br>IdClasse<br>DataDiNascita<br>Matricola<br>Mail<br>Telefono<br>IdFiglio | IdUtente |
| RuoloUtente | Associa ad ogni Utenze.IdUtente un Ruolo.IdRuolo | IdUtente<br>IdRuolo | IdUtente<br>IdRuolo |
| Ruoli | Ruolo degli utenti | IdRuolo<br>Nome | IdRuolo |
| RuoloPermesso | Associa ad ogni Ruolo.IdRuolo un Permesso.IdPermesso | IdRuolo<br>IdPermesso | IdRuolo<br>IdPermesso |
| Permessi | Permessi degli utenti | IdPermesso<br>Nome | IdPermesso |
| Classi | Tabella delle classi esistenti nell'anno corrente | IdClasse<br>Anno<br>Corso<br>Sezione | IdClasse |
| GestioneEventi | Associa ad Utenze.IdUtente un Eventi.IdEvento | IdEvento<br>IdInsegnante | IdEvento<br>IdInsegnante |
| Partecipanti | Per ogni evento specifica i partecipanti | IdPartecipante<br>IdMomento<br>IsPresente | IdMomento<br>IdPartecipante |
| Eventi | Informazioni basilari di ciascun evento | IdEvento<br>Descrizione<br>Nome<br>CodTelegram<br>ImmAnteprima | IdEvento |
| MomentiEventi | Per ogni evento indica le date e i luoghi in cui si svolgera` | IdMomento<br>IdEvento<br>Luogo<br>Data<br>OraInizio<br>OraFine | IdMomento |
| Allegati | Tabella contenente gli eventuali Allegati.IdAllegato delle comunicazioni | IdAllegato<br>File<br>NomeAllegato | IdAllegato |
| MaterialiEventi | Collega Eventi a Materiali | IdEvento<br>IdMateriale | IdEvento<br>IdMateriale |
| Materiali | Contiene i materiali di un evento | IdMateriale<br>Materiale<br>NomeMateriale | IdMateriale |
| Comunicazioni | Generica comunicazione di un evento | IdComunicazione<br>IdEvento<br>Data<br>Ora<br>IdUtenteCreatore<br>Titolo<br>Testo<br>IdAllegato | IdComunicazione |
| MessaggiTelegram | Contiene traccia di tutti i messaggi Telegram in cui il bot è presente | IdMessaggio<br>IdEvento<br>UtenteTelegram<br>TestoMessaggio<br>IdFile<br>NomeFile<br>DataOra | IdMessaggio |


