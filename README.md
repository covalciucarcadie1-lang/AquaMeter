# AquaMeter

**Autor:** Covalciuc Arcadie (PT-215)

AquaMeter este o aplicație desktop pentru evidența citirilor contorului de apă. Utilizatorul înregistrează data, indicația curentă și tariful, iar aplicația calculează consumul în metri cubi și costul, păstrează istoricul și permite actualizarea tarifului.

## Funcții descrise în lucrările anterioare

- Înregistrarea unei citiri și validarea datelor
- Calcularea consumului ca diferență dintre indicația curentă și cea precedentă
- Calcularea costului folosind tariful salvat
- Salvarea locală a înregistrărilor în SQLite
- Consultarea istoricului consumului și costurilor
- Modificarea tarifului pentru calculele viitoare

## Structura repository-ului

- `documentatie/` - specificația din LP2 și modelarea UML din LP3
- `prototip/` - wireframe AquaMeter creat pe baza specificației LP2
- `diagrame/` - diagrame UML extrase din documentele LP2 și LP3

## Formula de calcul

`consum = indicația curentă - indicația precedentă`

`cost = consum × tarif`

Exemplu: pentru indicațiile 121,4 m³ și 125,6 m³ și tariful de 18,50 lei/m³, consumul este 4,2 m³, iar costul este 77,70 lei.

## Fluxul principal

1. Utilizatorul introduce data, indicația curentă și tariful.
2. Aplicația validează datele și compară indicația cu ultima citire.
3. Pentru date valide, calculează consumul și costul, apoi salvează citirea.
4. Utilizatorul poate consulta istoricul sau modifica tariful pentru calculele viitoare.


