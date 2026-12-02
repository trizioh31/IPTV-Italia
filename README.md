# IPTV Italia — lista M3U e guida EPG

Raccolta automatica, aggiornata ogni giorno, di due cose:

- **`iptvitaplus.m3u`** — playlist M3U di canali TV italiani (Rai, Mediaset,
  televisioni locali e regionali, canali FAST), ordinata per gruppi
  (Rai, Mediaset, Sport, Film e serie, Notizie, e così via) e con numerazione
  LCN. Ogni canale viene verificato prima della pubblicazione: se il flusso
  non risponde, il canale non entra in lista.
- **`epg-completo.xml`** — guida programmi (XMLTV) unificata, costruita
  unendo più sorgenti EPG e allineata ai `tvg-id` della lista: il palinsesto
  compare sul canale giusto senza configurazioni a mano.

## Come si usa

Nella propria app (TiviMate, OTT Navigator e simili):

- **Lista M3U**: `https://raw.githubusercontent.com/trizioh31/IPTV-Italia/main/iptvitaplus.m3u`
- **Guida EPG (XMLTV)**: `https://raw.githubusercontent.com/trizioh31/IPTV-Italia/main/epg-completo.xml`

## Fonti dei contenuti

Nessun canale è ospitato qui: la lista contiene solo collegamenti a flussi
pubblici già disponibili online, presi da questi progetti e servizi:

- Liste e verifica dei flussi: [iptv-italia-builder](https://github.com/Ric-82/iptv-italia-builder)
- Guida EPG nazionale: [iptv-epg.org](https://iptv-epg.org)
- Guida EPG tvit: [tvit.leicaflorianrobert.dev](https://tvit.leicaflorianrobert.dev/epg/list.xml)
- Canali FAST Pluto TV e Samsung TV Plus: [i.mjh.nz](https://i.mjh.nz/)
- Canali FAST e Rakuten: [epgshare01](https://epgshare01.online/epgshare01/)

Tutti i contenuti appartengono ai rispettivi proprietari. Questo repository
si limita a raccogliere, ordinare e pubblicare palinsesti già pubblici.
