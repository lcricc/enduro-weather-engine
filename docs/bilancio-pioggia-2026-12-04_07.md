# Bilancio scientifico ENDURO · 4–7 dicembre 2026

Su **235.028 ore-stazione** italiane confrontabili, 2.472 hanno registrato almeno 0,1 mm. Il voto 5/8 ha rilevato **177 eventi** (7,16%), con **2.295 miss**, **828 falsi allarmi** e **CSI 0,0536**. Sette modelli singoli hanno un CSI superiore. GFS raggiunge 0,0773 e AIFS 0,0766. GFS coglie 233 eventi in più di AIFS al prezzo di 2.963 falsi allarmi aggiuntivi. I quattro giorni non consentono di stabilire una superiorità generale.

## Campione e regole di verifica

Giorni civili in Europe/Rome, assegnati all’inizio dell’accumulo. La finestra va dalle 00:00 del 4 alle 00:00 dell’8 dicembre, estremo finale escluso. Un evento è una combinazione univoca di rete, stazione e ora. Ogni metodo usa esattamente le stesse righe. Le ore-stazione pesano ugualmente, quindi le frequenze dipendono anche dalla densità della rete.

Per ciascun ciclo ho richiesto otto modelli distinti, un valore finito e non negativo per ciascuno, coordinate concordi e stazione nel catalogo regionale italiano. L’ora deve iniziare dopo l’acquisizione e dopo la pubblicazione verificabile del file. La fine dell’accumulo deve cadere entro 24 ore dall’orario di acquisizione del CSV. Nel parziale del 6 quel campo indica l’avvio della raccolta, quindi ho conservato quel limite superiore prudenziale e imposto separatamente la disponibilità effettiva del file. Fra eventuali cicli sovrapposti vale il più recente ammissibile.

Per le osservazioni ho unito le copie dei CSV MeteoHub prima di ricostruire gli accumuli. Ho applicato le firme BUFR B13011 al suolo, le unità ammesse e la ricostruzione del validatore del repository. Ha priorità l’accumulo orario diretto valido. In sua assenza servono sottointervalli contigui che coprano tutta l’ora e forniscano un totale univoco. Soglia inclusiva di 0,1 mm sia per i modelli sia per il pluviometro.

| Dicembre | Ore civili coperte | Stazioni | Ore-stazione | Ore-stazione con pioggia |
| --- | --- | --- | --- | --- |
| 4 | 24 | 2.941 | 67.563 | 581 |
| 5 | 24 | 2.941 | 62.818 | 342 |
| 6 | 23 | 2.928 | 51.541 | 606 |
| 7 | 21 | 2.937 | 53.106 | 943 |
| Totale | 92 | 2.950 | 235.028 | 2.472 |

Sono rappresentate tutte le 20 regioni in ciascun giorno. Il 6 manca l’ora 07:00–08:00 e il 7 mancano le tre ore 06:00–09:00. Il file parziale del 6 riduce anche il numero di stazioni valutabili in alcune ore. I dati dei quattro giorni coprono 92 delle 96 ore civili.

Sulle 190.141 ore-stazione abbinate provenienti dai cicli conclusi, il numero di voti ricalcolato dai singoli modelli coincide in ogni caso con quello archiviato da ENDURO. Le altre 44.887 ore-stazione provengono dal CSV parziale del 6.

## Previsioni categoriche

Ogni cella riporta **hit / miss / falsi allarmi / CSI**. CSI = hit / (hit + miss + falsi allarmi). Il totale usa i conteggi cumulati. Il voto 5/8 segnala pioggia quando almeno cinque modelli superano o eguagliano la soglia. Per dare anche alla probabilità un confronto categorico, la riga *p ≥ 50%* usa una soglia esplicita, pari ad almeno sette voti con questa calibrazione.

| Metodo | 4 dic | 5 dic | 6 dic | 7 dic | Totale |
| --- | --- | --- | --- | --- | --- |
| 5/8 | 0 / 581 / 0 / 0,0000 | 1 / 341 / 16 / 0,0028 | 81 / 525 / 480 / 0,0746 | 95 / 848 / 332 / 0,0745 | 177 / 2.295 / 828 / 0,0536 |
| p ≥ 50% | 0 / 581 / 0 / 0,0000 | 0 / 342 / 0 / 0,0000 | 13 / 593 / 102 / 0,0184 | 27 / 916 / 87 / 0,0262 | 40 / 2.432 / 189 / 0,0150 |
| ecmwf_ifs025 | 0 / 581 / 0 / 0,0000 | 0 / 342 / 436 / 0,0000 | 144 / 462 / 1.111 / 0,0839 | 173 / 770 / 778 / 0,1005 | 317 / 2.155 / 2.325 / 0,0661 |
| ecmwf_aifs025_single | 0 / 581 / 0 / 0,0000 | 0 / 342 / 0 / 0,0000 | 165 / 441 / 1.888 / 0,0662 | 248 / 695 / 1.035 / 0,1254 | 413 / 2.059 / 2.923 / 0,0766 |
| icon_seamless | 0 / 581 / 15 / 0,0000 | 7 / 335 / 346 / 0,0102 | 130 / 476 / 799 / 0,0925 | 70 / 873 / 399 / 0,0522 | 207 / 2.265 / 1.559 / 0,0514 |
| gfs_seamless | 0 / 581 / 0 / 0,0000 | 12 / 330 / 837 / 0,0102 | 215 / 391 / 2.644 / 0,0662 | 419 / 524 / 2.405 / 0,1251 | 646 / 1.826 / 5.886 / 0,0773 |
| meteofrance_seamless | 0 / 581 / 87 / 0,0000 | 8 / 334 / 464 / 0,0099 | 140 / 466 / 1.363 / 0,0711 | 198 / 745 / 1.167 / 0,0938 | 346 / 2.126 / 3.081 / 0,0623 |
| ukmo_seamless | 0 / 581 / 86 / 0,0000 | 8 / 334 / 529 / 0,0092 | 142 / 464 / 2.019 / 0,0541 | 182 / 761 / 948 / 0,0962 | 332 / 2.140 / 3.582 / 0,0548 |
| gem_seamless | 0 / 581 / 0 / 0,0000 | 1 / 341 / 277 / 0,0016 | 104 / 502 / 961 / 0,0664 | 201 / 742 / 1.053 / 0,1007 | 306 / 2.166 / 2.291 / 0,0642 |
| arpege_world | 0 / 581 / 31 / 0,0000 | 4 / 338 / 495 / 0,0048 | 105 / 501 / 1.209 / 0,0579 | 189 / 754 / 1.083 / 0,0933 | 298 / 2.174 / 2.818 / 0,0563 |

## Probabilità calibrate

Configurazione fissata al commit del 4 dicembre alle 09:05 CET, ID 53b8c11116c77ffc. Lo storico registrato nel JSON copre 19 giorni dal 15 novembre al 3 dicembre inclusi, con 997.072 ore-stazione e 111.697 eventi. Per ogni numero di voti v ho applicato p(v) = (eventi storici con v voti + 1) / (ore-stazione storiche con v voti + 2). È una verifica retrospettiva a parametri fissi su giorni successivi allo storico. Gli input previsionali erano disponibili prima dell’evento. Le probabilità operative archiviate nei cicli del 3, 4 e 7 dicembre avevano un ID diverso.

Il Brier score è la media di (p − osservazione binaria)² e migliora quando diminuisce. Il confronto usa sia la frazione grezza di voti v/8 sia la frequenza costante dello storico, 11,20%. BSS = 1 − Brier calibrato / Brier del riferimento storico.

| Dicembre | p media | Pioggia osservata | Brier calibrato | Brier v/8 | Brier storico costante | BSS storico |
| --- | --- | --- | --- | --- | --- | --- |
| 4 | 1,14% | 0,86% | 0,008537 | 0,008669 | 0,019222 | 55,59% |
| 5 | 1,28% | 0,54% | 0,005556 | 0,006935 | 0,016774 | 66,88% |
| 6 | 2,12% | 1,18% | 0,011948 | 0,019101 | 0,021673 | 44,87% |
| 7 | 1,89% | 1,78% | 0,016634 | 0,019614 | 0,026328 | 36,82% |
| Totale | 1,56% | 1,05% | 0,010318 | 0,012966 | 0,020711 | 50,18% |

La calibrazione riduce il Brier del 20,43% rispetto a v/8 sui quattro giorni. Sovrastima però la frequenza media e anche quella osservata in tutte le classi da quattro a otto voti. Lo scarto è particolarmente ampio con sette od otto voti, classi che insieme contano solo 229 casi. Con zero voti si concentrano 1.465 ore-stazione piovose, il 59,3% di tutti gli eventi osservati.

| Voti | Ore-stazione | Eventi | p calibrata | Frequenza osservata |
| --- | --- | --- | --- | --- |
| 0 | 221.603 | 1.465 | 1,13% | 0,66% |
| 1 | 6.706 | 266 | 3,21% | 3,97% |
| 2 | 3.177 | 254 | 6,51% | 7,99% |
| 3 | 1.697 | 188 | 11,87% | 11,08% |
| 4 | 840 | 122 | 19,36% | 14,52% |
| 5 | 496 | 78 | 27,25% | 15,73% |
| 6 | 280 | 59 | 38,38% | 21,07% |
| 7 | 173 | 25 | 54,82% | 14,45% |
| 8 | 56 | 15 | 75,41% | 26,79% |

## Episodi misurati

- **4 dicembre.** Nessuno degli otto modelli ha colpito una delle 581 ore-stazione piovose. A Serrarossa, in Calabria, il pluviometro ha misurato 5,8 mm tra le 01:00 e le 02:00 con zero voti. A Capracotta, in Molise, ha misurato 3,6 mm tra le 13:00 e le 14:00, ancora con zero voti.
- **5 dicembre.** Il 5/8 ha colpito una sola delle 342 ore-stazione piovose. A Capracotta si sono misurati 8,4 mm in dieci ore piovose, tutte con zero voti.
- **6 dicembre.** Tra le 18:00 e le 19:00, in Sicilia, Solarino ha misurato 9,5 mm e Siracusa SIAS 8,6 mm. In entrambe le stazioni hanno votato pioggia sei modelli. Nel campione nazionale ICON ha ottenuto il CSI giornaliero più alto, 0,0925.
- **7 dicembre.** La Sicilia ha registrato 683 delle 943 ore-stazione piovose. A Messina SP44 si sono misurati 7,5 mm tra le 00:00 e le 01:00 con zero voti. A San Corrado si sono misurati 5,2 mm tra le 19:00 e le 20:00 con cinque voti.

### Appennino centrale

Tutte le stazioni seguenti hanno 92 ore abbinate. Capracotta (1.385 m) ha misurato 25,2 mm su 22 ore piovose, tutte con zero voti. Di queste, otto cadono il 4 dicembre per 16,0 mm. Norcia ha misurato 0,2 mm il 6 dicembre tra le 10:00 e le 11:00, con zero voti. Borgorose, Monte Prata e Monte Terminillo hanno registrato 0,0 mm nelle ore verificate. Questi riscontri locali non permettono di attribuire i miss all’orografia, né di inferire la fase liquida o solida della precipitazione dal solo accumulo.

## Fonti e tracciabilità

- [Calibrazione congelata](https://github.com/lcricc/enduro-weather-engine/blob/d31c1fcd710a4756873f3c9c19854896d4f5e028/rain-v01.json) e [formula ENDURO](https://github.com/lcricc/enduro-weather-engine/blob/d31c1fcd710a4756873f3c9c19854896d4f5e028/enduro_rain_v01.py).
- [Metadati BUFR ammessi](https://github.com/lcricc/enduro-weather-engine/blob/99c75a894117bbc529f2f9af6666d86550632fca/meteohub_approved_metadata.json) e [ricostruzione oraria](https://github.com/lcricc/enduro-weather-engine/blob/99c75a894117bbc529f2f9af6666d86550632fca/validate_meteohub.py).

Previsioni Open-Meteo conservate da ENDURO. Le pubblicazioni sotto sono in UTC. Ho verificato il digest SHA-256 di ciascun archivio rispetto ai metadati GitHub.

| Archivio previsionale | Disponibilità usata (UTC) | Ore-stazione eleggibili prima delle osservazioni |
| --- | --- | --- |
| [47050579842](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-forecasts-47050579842) | 2026-12-03T08:14:38Z | 27.819 |
| [47273461727](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-forecasts-47273461727) | 2026-12-04T07:08:35Z | 71.047 |
| [47482714261](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-forecasts-47482714261) | 2026-12-05T06:54:09Z | 71.070 |
| [CSV parziale del 6](https://github.com/lcricc/enduro-weather-engine/actions/runs/47612017736/artifacts/15974616555) | 2026-12-06T06:32:28Z | 48.535 |
| [47756228213](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-forecasts-47756228213) | 2026-12-07T07:07:01Z | 46.275 |

Osservazioni tratte da **35 archivi** pubblicati dal 4 dicembre alle 02:57:50 UTC all’8 dicembre alle 08:13:54 UTC. Da ciascuno ho letto il file observations_clean.csv. L’elenco seguente identifica le copie effettivamente unite.

- 4 dicembre · [47255327702](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47255327702), [47270139124](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47270139124), [47295753847](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47295753847), [47318359937](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47318359937), [47348890329](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47348890329), [47378842585](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47378842585), [47412966787](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47412966787), [47440268136](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47440268136).
- 5 dicembre · [47466523708](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47466523708), [47480127110](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47480127110), [47496789202](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47496789202), [47510576153](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47510576153), [47527517129](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47527517129), [47542491582](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47542491582), [47560923241](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47560923241), [47577121720](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47577121720).
- 6 dicembre · [47595812979](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47595812979), [47609945951](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47609945951), [47625501648](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47625501648), [47639609756](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47639609756), [47657327849](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47657327849), [47673318622](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47673318622), [47692681089](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47692681089), [47710440214](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47710440214).
- 7 dicembre · [47733041803](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47733041803), [47752529073](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47752529073), [47780209364](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47780209364), [47804877497](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47804877497), [47838242933](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47838242933), [47869883494](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47869883494), [47909152363](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47909152363), [47937420469](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47937420469).
- 8 dicembre · [47968252304](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47968252304), [47989281425](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-47989281425), [48017260962](https://github.com/lcricc/enduro-weather-engine/releases/tag/meteohub-observations-48017260962).
