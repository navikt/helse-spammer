# Spammer

![Bygg, test og deploy](https://github.com/navikt/helse-spammer/actions/workflows/main.yml/badge.svg)

Lytter etter hendelser på rapiden og lager meldinger til Slack når noe bør følges opp, eller når en annen app vil si fra om noe.

## Hva appen gjør

- **Apper som er nede:** Sier fra når en app på rapiden ikke svarer på ping, eller når enkelte instanser henger etter. Appen varsler ikke om natten.
- **Utbetalinger som feiler:** Sier fra når Oppdrag har avvist en utbetaling, eller når den har feilet.
- **Påminnelser:** Sier fra når en vedtaksperiode har blitt påminnet mange ganger i en tilstand der den venter på noe, for eksempel simulering eller utbetaling. Varslene for samme vedtaksperiode samles i én tråd.
- **Mulige looper:** Sier fra når en vedtaksperiode ser ut til å hoppe fram og tilbake mellom to tilstander, med lenker til logger, Spanner og Speil.
- **Avstemming:** Forteller hvor mange oppdrag som ble avstemt mot Oppdrag.
- **Slackmeldinger fra andre apper:** Andre apper kan be Spammer poste en melding ved å sende hendelsen `slackmelding` på rapiden.

## Integrasjoner

- **Mottar** hendelser på rapiden: status for appene fra Speider, utbetalingsstatus og avstemminger fra Spenn, påminnelser fra Spock, mulige looper fra Spetakkel og slackmeldinger fra blant andre Spleis, Spaghet, Spoiler, Spokelse og Spregulering.
- **Sender** meldinger til Slack-kanalene til teamet.
- **Lagrer** Slack-trådene for vedtaksperioder i en egen database. Databasen finnes bare i prod, så i dev poster appen ikke varsler om påminnelser og feilede utbetalinger.

## Oppgradering av gradle wrapper

Finn nyeste versjon av gradle her: https://gradle.org/releases/

`./gradlew wrapper --gradle-version $gradleVersjon`

## Henvendelser

Spørsmål knyttet til koden eller prosjektet kan stilles som issues her på GitHub.

### For NAV-ansatte

Interne henvendelser kan sendes via Slack i kanalen [#sykepenger-værsågod](https://nav-it.slack.com/archives/C019637N90X).
