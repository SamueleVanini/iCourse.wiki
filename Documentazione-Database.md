Entita` | Descrizione | Attributi | Identificatore 
| ------------- | ------------- | ------------- | ------------- |
| Utenze | Utente generico | IdUtente, Username, Password, Nome, Cognome, IdClasse, DataDiNascita, Matricola, Mail, Telefono, IdFiglio | IdUtente |
| RuoloUtente | Associa ad ogni Utenze.IdUtente un Ruolo.IdRuolo | IdUtente, IdRuolo | IdUtente, IdRuolo |
| Ruoli | Ruolo degli utenti | IdRuolo, Nome | IdRuolo |
| RuoloPermesso | Associa ad ogni Ruolo.IdRuolo un Permesso.IdPermesso | IdRuolo, IdPermesso | IdRuolo, IdPermesso |
| Permessi | Permessi degli utenti | IdPermesso, Nome | IdPermesso |
| Classi | Classe frequentata dallo studente | IdClasse, Anno, Corso, Sezione | IdClasse |
| GestioneEventi | Associa ad Utenze.IdUtente un Eventi.IdEvento | IdEvento, IdInsegnante | IdEvento, IdInsegnante |
| Partecipanti | Per ogni evento specifica i partecipanti | IdEvento, IdPartecipante, IsPresente | IdEvento, IdPartecipante |
| Eventi | Informazioni basilari di ciascun evento | IdEvento, Descrizione, Nome, CodTelegram | IdEvento |
| MomentiEventi | Per ogni evento indica le date e i luoghi in cui si svolgera` | IdEvento, Luogo, Data, OraInizio, OraFine | IdEvento, Luogo, Data, OraInizio |


|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

Relazione | Descrizione | Entita` Coinvolte | Attributi
| ------------- | ------------- | ------------- | ------------- |
|  |  |  |  |
|  |  |  |  |