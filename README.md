# Agri Bekker Bord

Die winkel-bord: 'n groot, visuele skerm wat almal se take vir vandag en die week wys. Net kyk, niks kan verander word nie.

- Adres: https://agribekker-ops.github.io/bord/ (maak dit eenmalig oop met die skakel wat `maakBord()` in die taakbord se Apps Script gee: `…/bord/?k=sleutel`)
- Dit is dieselfde app as die taakbord, met sy eie adres, ikoon en aanmelding, sodat dit langs die admin-app op een tablet kan sit.
- **Moenie `index.html`, `sw.js` of `config.js` hier met die hand verander nie.** Wysig die taakbord (repo Agribekker-ops/taakbord) en draai daar `python3 tools/maak-bord.py ../bord`, dan commit en push hierdie repo.
- Lees eers `apps-script/README.md` in die taakbord-repo.
