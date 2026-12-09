# Den store julequizen – veiledning

Hele spillet ligger i én fil: `index.html`.

## 1. Legg filen ut på nett (gratis, ca. 5 min)
Mobilene må kunne åpne spillet, så filen må ligge på en vanlig https-adresse. To enkle alternativer:
- **Netlify Drop** (app.netlify.com/drop): lag en gratis konto og dra mappen `julequiz` inn i nettleseren. Da får du en adresse som `https://noe-tilfeldig.netlify.app`.
- **GitHub Pages**: legg `index.html` i et repo og slå på Pages.

## 2. Før festen (på PC-en som skal kobles til storskjermen)
1. Åpne adressen i Chrome eller Edge på PC-en. Da vises storskjerm-/vertsvisningen.
2. Trykk **Oppsett** og last opp ett bilde per kollega. **Filnavnet er fasit**: `Kari Nordmann.jpg` gir svaret «Kari Nordmann».
3. Klikk på ansiktet i hvert bilde og juster «Ansiktsstørrelse», slik at forkledningen sitter riktig. Sjekk med knappene Trinn 1–3. Velg også forkledning (Grinchen, Julenissen, Alven eller Lucia).
4. Bildene lagres bare i nettleseren på denne PC-en og sendes aldri til mobilene.

## 3. Under spillet
- Deltakerne skanner QR-koden (eller går til adressen og taster den firesifrede koden) og skriver inn navnet sitt. Det er plass til maks 40 spillere. Klikk på × ved et navn for å fjerne det.
- Bruk **mellomrom / Enter / høyre piltast** eller den gule knappen for å gå videre.
- **Del 1:** 12 oppgaver (5 sanger og 7 filmer). **Del 2:** én oppgave per kollega. Hver oppgave har tre trinn på 10 sekunder. Tiden kan endres under Oppsett.
- Poeng: riktig svar gir 1000 poeng, som synker til 500 jo lenger du venter. Stillingen vises etter hver 3. oppgave. Til slutt kåres 3., 2. og 1. plass.
- Lastes storskjermen inn på nytt, kan spillet fortsette med samme kode og samme poeng.

## Test hjemme først
- Legg til `?local` bak adressen (f.eks. `https://…/?local`) og åpne «mobilen» i et annet vindu i **samme nettleser** med `?local#KODE`. Da kan du teste uten nettverk.
- Test også på ekte: skann QR-koden med to mobiler, én på wifi og én på 4G/5G.

## Hvis mobilene ikke får koblet seg til
- Mobilen viser nå en forklaring og en «Prøv igjen»-knapp hvis tilkoblingen tar tid. Første tips: slå av wifi og bruk mobildata (eller omvendt).
- Storskjermen viser «Klar – mobilene kan melde seg på» under QR-koden når den er klar.
Spillet bruker PeerJS (direkte tilkobling mellom nettleserne). Noen bedriftsnett blokkerer dette.
- Den enkleste løsningen er ofte å la PC-en bruke delt internett fra en mobil.
- Blokkerer jobbnettet direkte tilkoblinger, kan du legge inn en gratis TURN-server (f.eks. fra metered.ca) i `TURN_SERVERS` øverst i skriptet.
- Det mest robuste alternativet er Firebase: lag et gratis prosjekt på firebase.google.com, slå på *Realtime Database* (testmodus) og lim inn config-objektet i `FIREBASE_CONFIG` øverst i skriptet i `index.html`.

## Feil svaralternativer
- Et riktig svar vises bare i oppgaven der det er riktig – aldri som feil alternativ i andre oppgaver.
- Sanger og filmer: de feile alternativene trekkes kun fra ekstralistene (`SONG_DECOYS` og `FILM_DECOYS` øverst i skriptet).
- Kollegaer: de feile alternativene trekkes kun fra lista «Flere navn» under **Oppsett** (navn som også står på et bilde, hoppes over). Der kan du legge til og fjerne navn, ett per linje. Del 2 virker allerede fra ett bilde.

## Endre sitater
Sitatene ligger i `QUIZ`-lista øverst i skriptet. De er fritt gjenfortalt i stil med samtidige anmeldelser og er ikke ordrette sitater. Du kan gjerne bytte dem ut med ekte sitater.
