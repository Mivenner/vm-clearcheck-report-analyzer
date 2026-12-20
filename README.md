# VM ClearCheck Report Analyzer

Strumento gratuito per leggere i rapporti HTML di [VM ClearCheck](https://github.com/Mivenner/vm-clearcheck) e ottenere una scheda segnali chiara: versione, punteggio prima/dopo, azioni ed errori, spazio liberato, punto di ripristino, misura dopo il riavvio, problemi di rete e presenza di programmi di accesso remoto o gaming tra le azioni eseguite.

**Pagina online:** https://mivenner.github.io/vm-clearcheck-report-analyzer/

## Privacy

Il rapporto viene letto **solo nel browser**: nessun invio, nessun salvataggio, nessun tracciamento. Il riepilogo generato è anonimizzato (niente nome PC, IP, percorsi utente o email) e può essere copiato o scaricato in Markdown.

## Limiti di lettura

- Le **azioni eseguite non sono il piano proposto**: l'assenza di AnyDesk/RustDesk/Steam tra le azioni fatte non prova che non fossero proposte.
- Misura dopo assente significa in attesa di riavvio, non fallimento.
- Punteggio entro ±3 = sostanzialmente invariato.

## Uso

Apri la pagina, trascina o seleziona un rapporto HTML di VM ClearCheck, oppure prova il rapporto dimostrativo con dati fittizi. Nessuna installazione: un solo file `index.html`.

---

# VM ClearCheck Report Analyzer (English)

Free tool to read [VM ClearCheck](https://github.com/Mivenner/vm-clearcheck) HTML reports and get a clear signal sheet: version, before/after score, actions and errors, freed space, restore point, post-reboot measurement, network issues, and remote-access or gaming programs among the actions performed.

**Online:** https://mivenner.github.io/vm-clearcheck-report-analyzer/

**Privacy:** the report is read **only in your browser** — nothing is uploaded, stored, or tracked. The generated summary is anonymized (no PC name, IP, user paths, or email) and can be copied or downloaded as Markdown.

**Reading limits:** performed actions are not the proposed plan (absence of AnyDesk/RustDesk/Steam among performed actions does not prove they were not proposed); a missing post-reboot measurement means awaiting reboot, not failure; a score within ±3 is substantially unchanged.

## License

MIT — see [LICENSE](LICENSE).
