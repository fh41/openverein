## Worum geht es?

Wer Anträge, Kündigungen oder Auslagen bearbeitet, kann sich jetzt per E-Mail über neue Eingänge informieren lassen. Unter **Einstellungen → Benachrichtigungen** wählt jeder Verwaltungszugang selbst aus, welche Hinweise er für seinen Verein erhalten möchte. Alle Optionen sind anfangs ausgeschaltet. Eine gemeinsame Pause erhält die Auswahl.

| Ereignis | Wer kann den Hinweis abonnieren? |
| --- | --- |
| Neuer Mitgliedsantrag | Mitgliederverwaltung mit vereinsweitem Schreibrecht |
| Kündigungswunsch aus dem Mitgliederportal | Mitgliederverwaltung mit Schreibrecht für das betroffene Mitglied |
| Neue Auslage eingereicht | Buchhaltung mit vereinsweitem Schreibrecht und erforderlichem zweiten Faktor |

Die Auswahl richtet sich nach den effektiven Rechten einschließlich eigener Rollen. Mehrere passende Rollen ergeben nur einen Eintrag und einen Versandauftrag pro Zugang und Ereignis.

Der bestehende Mailworker prüft vor jedem Versandversuch Konto, Auswahl, Vereinszugehörigkeit und Berechtigungen erneut. Die E-Mail verweist auf den zuständigen Bereich und enthält keine Mitglieds- oder Bankdaten. SMTP-Fehler blockieren den fachlichen Vorgang nicht. Bestätigungen an Antragstellende bleiben unabhängig von der persönlichen Auswahl.

## OpenSpec

`persoenliche-benachrichtigungen` ist vollständig bearbeitet und im Strict-Modus validiert. Migration `0149_personal_notifications.sql` ergänzt die persönlichen Einstellungen und die Versandwarteschlange. Offene Aufträge verfallen nach einem Tag.

## Prüfungen

- 51 Tests in `notifications`, `agentTokens`, `fullExport`, `membersTermination` und `messages` bestanden, jeweils mit einem Worker.
- Playwright prüft Auswahl, Pause und Neuladen in `e2e/notifications.spec.ts`.
- Ein Testantrag hat in Mailpit sowohl die Eingangsbestätigung als auch den separaten internen Hinweis ausgelöst.
- Manuell mit Demodaten getestet. Die vollständigen Testsuiten stehen für die CI aus.

## Checkliste

- [x] Typecheck und ESLint
- [ ] Vollständige Testsuiten in der CI
- [x] OpenSpec-Change angelegt, Archivierung nach dem Merge
- [x] GET und PUT unter `/api/v1/auth/me/notifications` mit Zod-Schemata und aktualisiertem OpenAPI-Snapshot
- [x] Neue nummerierte Migration, bestehende Migrationen unverändert
- [x] Audit-Ereignisse in derselben Transaktion
- [x] Geld- und Datumsformate unverändert
- [x] Deutsche Du-Ansprache und bestehende Design-Tokens
- [x] Ausschließlich fiktive Daten in Tests und Screenshots

## Screenshots

Bisher gab es keine persönliche Auswahl für diese Ereignisse.

### Admin mit allen drei Optionen im hellen Design

![Persönliche Benachrichtigungen als Admin](https://raw.githubusercontent.com/fh41/openverein/688b43623eb2d5d524139808342acfc42a476a4a/hell.png)

### Mitgliederverwaltung im dunklen Design

![Mitgliederverwaltung ohne Finanzoption](https://raw.githubusercontent.com/fh41/openverein/688b43623eb2d5d524139808342acfc42a476a4a/dunkel.png)
