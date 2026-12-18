# OpenZen S3 – iPhone (IPA)

1. Maak een nieuwe GitHub-repo en upload alles uit deze map (inclusief de map .github).
2. Ga naar Actions, kies "Build IPA" en klik Run workflow.
3. Na ongeveer 10 minuten staat onder Artifacts "openzen-s3-ipa". Download en pak uit: dat geeft OpenZenS3.ipa.
4. Deze IPA is NIET ondertekend. Apple laat hem pas installeren na ondertekenen:
   - Sideloadly (Windows of Mac): sluit je iPhone aan, sleep de IPA erin, log in met een gratis Apple ID. De app werkt dan 7 dagen en moet daarna opnieuw worden geinstalleerd.
   - AltStore doet hetzelfde draadloos.
   - Met een betaald Apple Developer-account (99 dollar per jaar) kun je hem langer ondertekenen of via TestFlight delen.

De app zelf zit in www/index.html.
