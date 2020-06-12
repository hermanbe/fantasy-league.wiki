Vi skal lage en fotball-betting app, der det er mulig å tippe resultater på fotballkamper.
Også mulighet for å tracke fantasy scores.

Feature-list:
* Konto med innlogging
* Betting
* Resultater
* Historikk
* Head-to-head sammenligning
* Pulle kamper automatisk fra e.g. Premier League
* Pulle resultater etter kamper er ferdig og stenge betting
* Integere med Teams (poster der i egen kanal når en kamp er ferdig etc.)

Forslag til auth: Facebook eller google integrasjon med OAuth. Dette er veldig enkelt, det finnes ferdige react libraries som tar seg av det.

Forslag: Bruk react-router til å vise forskjellige sider.

Forslag: Bruk puppeteer til GUI/E2E testing