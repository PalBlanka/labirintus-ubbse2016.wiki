A projektunk celja, hogy egy evolucios algoritmus kulonbozo nehezseg szintu palyakat generaljon a jateknak es minden jatszan vagyo szemely kiprobalhatja.

MVC (model-view-controller) semat hasznalunk a projekt felepitesben.

[images/seqDia.jpg](images/seqDia.jpg)

A NewWind() hivja meg a palya kirajzolasahoz a LevelGenerator()-t ami az Akadalyok() oszatly segitsegevel, nehezsegeket osszeadva mig el nem eri a palya nehezsegi szintjet, kigeneral egy palyat, amit a DrawGame() megvalosit.

Egy vendeg felhasznalo kivalasztja a kiprobalando szintet (3 gomb jeleniti meg a szinteket melyekhez tartozik egy nehezsegi fokszam) , a gomb megnyomasaval az algoritmusunk megkapja a szint fokszamat es ez altal elkezdi generalni a palyat amig el nem eri a fokszamot, majd ezt a palyat megjeleniti a program es lehet is jatszani, a kert nehezsegu palyan. (3 user story)