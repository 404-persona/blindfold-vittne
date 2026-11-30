# Blindfold: vittnet

Det här repot innehåller vittnet för Blindfold, en DNS-tjänst där servern inte får veta vilka namn du slår upp. Läs mer på https://blindfold.404haven.se.

`witness.json` listar kontrollsumman (SHA-256) för varje version av den signerade kopian (lager 1), varje ändringsfil och varje PIR-databas (lager 2) som Blindfold-servern har publicerat. Listan växer och ingen post tas bort.

Repot är en andra kanal som Blindfold-servern inte styr. Den installerade klienten jämför det servern levererar med listan här och vägrar använda en version som inte finns här. En server som visade en enskild användare en egen version skulle då behöva ändra det här repot också, och det syns i historiken.

Testsidan i webbläsaren kontrollerar inte listan. Det gör bara den installerade klienten.

## English

This repository holds the witness for Blindfold, a DNS service where the server does not learn which names you look up. See https://blindfold.404haven.se.

`witness.json` lists the SHA-256 checksum of every version of the signed copy (layer 1), every delta and every PIR database (layer 2) that the Blindfold server has published. The list only grows.

The repository is a second channel that the Blindfold server does not control. The installed client compares what the server delivers with this list and refuses a version that is not here. A server that showed one user a version of its own would also have to change this repository, and that shows in the history.

The test page in the browser does not check the list. Only the installed client does.
