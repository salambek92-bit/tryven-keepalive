# tryven-keepalive

Pinger https://tryven.onrender.com/api/health omtrent hvert 10. minutt, så gratisplanen på Render ikke sovner.
Offentlig repo = gratis Actions-minutter. Inneholder ingen kode eller hemmeligheter.

GitHub hopper ofte over planlagte kjøringer i stille repoer, og skrur dem av etter 60 dager uten aktivitet.
Derfor ligger den samme jobben også i tryven-repoet (`.github/workflows/keepalive.yml`), som er i aktiv bruk.
Denne cron-jobben er likevel beholdt som ekstra ping.

Tidsplan: minutt 3, 13, 23, 33, 43 og 53 hver time. Start manuelt under Actions om den har sovnet.
