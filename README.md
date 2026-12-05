# tryven-keepalive

Offentlig repo = gratis, ubegrenset med Actions-minutter. Inneholder ingen kode eller hemmeligheter.

- **Tryven:** pinger https://tryven.onrender.com/api/health (`.github/workflows/keepalive.yml`). Samme jobb ligger også i tryven-repoet, som er i aktiv bruk.
- **Favora:** pinger https://favora-app.onrender.com/api/ping (`.github/workflows/favora-keepwarm.yml`)

Planlagt omtrent hvert 10. minutt, så gratisplanen på Render ikke sovner. Tidsplanene er forskjøvet (Tryven: minutt 3, 13, 23, 33, 43, 53; Favora: 7, 17, 27, 37, 47, 57).

GitHub hopper ofte over planlagte kjøringer i stille repoer, og skrur dem av etter 60 dager uten aktivitet. Start manuelt under Actions om den har sovnet. For mer pålitelig vekking: cron-job.org eller UptimeRobot.
