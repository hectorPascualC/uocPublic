# PAC04 · Infografia i visualització

**Qui emet més en total i qui emet més per habitant?**

[Obrir el prototip a GitHub Pages](https://hectorpascualc.github.io/uocPublic/10-Infografia/PAC04/)

Prototip acadèmic d’Hèctor Pascual Comín per al Grau de Multimèdia de la UOC. L’Observatori del Carboni és una ONG fictícia creada per a aquesta activitat.

## Què es pot explorar

- Mapa de CO₂ per habitant, amb l’any 2019 com a vista inicial.
- Selecció d’any entre 1990 i 2019, filtre de regió i cerca de països.
- Classificació per emissions totals o per habitant.
- Comparació temporal de fins a quatre països.
- Explicació de les dades, limitacions i descàrrega en CSV.

## Dades i funcionament

El prototip utilitza el fitxer docent `Dataset_PAC4_InfyViz.xlsx`, amb els canvis de neteja explicats a «Sobre les dades». Les dades absents es mantenen com a absents. No s’han substituït per una versió més recent del conjunt de dades.

`index.html` conté el codi, les dades i la geometria del mapa. Es pot obrir directament i no necessita cap compilació ni servei de servidor. La geometria és de Natural Earth, de domini públic; l’avís de llicència de la projecció adaptada de d3-geo està inclòs al fitxer.
