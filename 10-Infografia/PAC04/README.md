# PAC04 · Infografia i visualització

**Qui emet més en total i qui emet més per habitant?**

[Obrir el prototip a GitHub Pages](https://hectorpascualc.github.io/uocPublic/10-Infografia/PAC04/)

Proposta acadèmica d’Hèctor Pascual Comín per a una ONG fictícia. El mapa, la taula amb barres i les dues gràfiques de línies s’han creat i publicat amb **Datawrapper**. El web de GitHub Pages els integra i permet canviar de secció i de mesura.

| Visualització | Datawrapper | CSV |
|---|---|---|
| Mapa de CO₂ per habitant, 2019 | https://datawrapper.dwcdn.net/phgC0/2/ | `dades/mapa_2019.csv` |
| Taula amb cerca, ordenació i barres, 2019 | https://datawrapper.dwcdn.net/lz0P9/1/ | `dades/taula_2019.csv` |
| Evolució per habitant, 1990–2019 | https://datawrapper.dwcdn.net/VI34q/1/ | `dades/evolucio_per_habitant.csv` |
| Evolució de totals, 1990–2019 | https://datawrapper.dwcdn.net/MOiuV/1/ | `dades/evolucio_totals.csv` |

## Dades i funcionament

Font: `Dataset_PAC4_InfyViz.xlsx`, facilitat a l’aula. Es conserva la selecció netejada i el registre de canvis. Les absències es mantenen. El mapa fa servir la base World de Datawrapper: hi ha 193 àrees amb valor; la taula inclou els 213 països i territoris de la selecció. Les línies comparen Espanya, els Estats Units i la Xina.

`index.html` només conté la presentació, la navegació i la integració responsive dels gràfics publicats. Cal connexió a Internet per carregar Datawrapper. No hi ha credencials ni cap servei propi de servidor. Els identificadors, la cobertura i les interaccions consten a `visualitzacions.json`.

Versió adaptada a Datawrapper el 23 de desembre de 2026. La versió anterior programada es conserva a l’historial de Git.
