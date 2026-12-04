# Export delle province per settore – Radar QN

Cartogramma di Dorling delle province (cerchi proporzionali alla quota sull'export italiano del primo semestre 2026, vicini alla posizione reale); toccando un cerchio si apre la treemap dei settori (area = peso sull'export 2026, colore = variazione sul primo semestre 2025). Legende continue.

- Dataviz: https://cosimofire.github.io/export-province/mappa/
- Indice con snippet per il CMS: https://cosimofire.github.io/export-province/

## Dati
- `data/export_settori_province_1sem.csv`: Istat, Statistiche del commercio estero (Coeweb), dataset `DF_DCSE_CPA_ATECO2007_COE_A_Q_CONJ`, scaricato il 28/11/2026. Export verso il mondo, valori correnti in milioni di euro, non destagionalizzati, provvisori. Primo semestre = I + II trimestre. Settori: sottosezioni CPA Ateco 2007. Le province sarde con nuovo assetto dal 2026 non hanno il dato 2025 (confrontabile = no).
- `data/province.geojson`: confini Istat delle unità territoriali sovracomunali al 1° gennaio 2026 (generalizzati, UTM 32N), semplificati.

Aggiornamento: l'11 dicembre 2026 Istat diffonde il III trimestre 2026 e i dati territoriali definitivi 2025.
