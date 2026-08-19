# ConsalusTV — rilasci

Qui vivono gli APK di **ConsalusTV** e il manifesto che l'app legge per
accorgersi da sola quando esce una versione nuova.

Questo repository è pubblico perché deve esserlo: l'app scarica
`aggiornamento.json` senza autenticarsi, e un token per farlo finirebbe
dentro l'APK, cioè in mano a chiunque lo apra. Il codice sorgente sta
altrove.

## Quale file scaricare

| Dispositivo | File |
|---|---|
| Fire TV Stick Lite / 2ª gen / TV box vecchi | `app-armeabi-v7a-release.apk` |
| Fire TV Stick 4K, Android TV e TV recenti | `app-arm64-v8a-release.apk` |
| Emulatore Android su PC | `app-x86_64-release.apk` |
| Nel dubbio | `app-universal-release.apk` (più pesante, va ovunque) |

Una volta installata, l'app propone da sola gli aggiornamenti successivi:
non serve tornare qui.

## `aggiornamento.json`

Descrive l'ultima versione: numero, novità, e per ogni processore
l'indirizzo dell'APK con la sua impronta SHA-256. L'app verifica
l'impronta prima di installare: se non corrisponde, il file viene
buttato.
