# SQL Gyakorlófeladatok — `konyvtar` adatbázis

> 22 feladat megoldással, könnyűtől összetettig. MySQL szintaxis.

## Sémák

```
konyvek      (id, cim, szerzo, kategoria, kiadas_ev, oldalszam, ar)
olvasok      (id, nev, varos, kor, foglalkozas, regisztracio_ev)
kolcsonzesek (id, konyvid, olvasoid, kezdes_datum, hatarido_datum, allapot)
```

**Lehetséges értékek**
- `kategoria`: `szépirodalom`, `krimi`, `sci-fi`, `fantasy`, `gyermek`, `ismeretterjesztő`, `történelem`
- `foglalkozas`: `diák`, `tanár`, `mérnök`, `orvos`, `nyugdíjas`
- `allapot`: `visszahozva`, `késik`, `aktív`

---

## 1. szint — egyszerű SELECT

### 1. Listázza az összes sci-fi könyv címét és szerzőjét.
```sql
SELECT cim, szerzo
FROM konyvek
WHERE kategoria = 'sci-fi';
```

### 2. Mely könyvek jelentek meg 2000 után? Évszám szerint növekvően.
```sql
SELECT cim, szerzo, kiadas_ev
FROM konyvek
WHERE kiadas_ev >= 2000
ORDER BY kiadas_ev;
```

### 3. Budapesti olvasók név szerinti sorrendben.
```sql
SELECT nev, kor, foglalkozas
FROM olvasok
WHERE varos = 'Budapest'
ORDER BY nev;
```

### 4. Az 5 legolcsóbb könyv címe és ára.
```sql
SELECT cim, ar
FROM konyvek
ORDER BY ar ASC
LIMIT 5;
```

### 5. Olyan könyvek, amelyek címében szerepel az "ember" szó.
```sql
SELECT cim, szerzo
FROM konyvek
WHERE cim LIKE '%ember%';
```

### 6. Olvasók, akik 30 és 50 év közöttiek.
```sql
SELECT nev, kor
FROM olvasok
WHERE kor BETWEEN 30 AND 50;
```

### 7. Jókai Mór könyvei.
```sql
SELECT cim, kiadas_ev
FROM konyvek
WHERE szerzo = 'Jókai Mór';
```

---

## 2. szint — aggregátumok és csoportosítás

### 8. Hány könyv van kategóriánként? Csökkenő sorrend.
```sql
SELECT kategoria, COUNT(*) AS db
FROM konyvek
GROUP BY kategoria
ORDER BY db DESC;
```

### 9. Kategóriánkénti átlagár, két tizedesre kerekítve.
```sql
SELECT kategoria, ROUND(AVG(ar), 2) AS atlagar
FROM konyvek
GROUP BY kategoria
ORDER BY atlagar DESC;
```

### 10. Városonkénti olvasószám — csak olyan városok, ahol legalább 3 olvasó van.
```sql
SELECT varos, COUNT(*) AS olvasok_szama
FROM olvasok
GROUP BY varos
HAVING COUNT(*) >= 3
ORDER BY olvasok_szama DESC;
```

> ⚠️ `WHERE` szűri a sorokat, **`HAVING` szűri a csoportokat**. Aggregátum (`COUNT`, `AVG`) csak `HAVING`-be mehet.

### 11. Foglalkozásonkénti legfiatalabb, legidősebb és átlagéletkor.
```sql
SELECT foglalkozas,
       MIN(kor) AS legfiatalabb,
       MAX(kor) AS legidosebb,
       ROUND(AVG(kor), 1) AS atlag
FROM olvasok
GROUP BY foglalkozas;
```

### 12. Hány különböző kategória van a könyvtárban?
```sql
SELECT COUNT(DISTINCT kategoria) AS kategoriak_szama
FROM konyvek;
```

### 13. Az 1900 előtt megjelent könyvek átlagos oldalszáma.
```sql
SELECT AVG(oldalszam) AS atlag_oldal
FROM konyvek
WHERE kiadas_ev < 1900;
```

---

## 3. szint — JOIN

### 14. Aktív kölcsönzések: könyv címe, olvasó neve, határidő.
```sql
SELECT k.cim, o.nev, kol.hatarido_datum
FROM kolcsonzesek kol
INNER JOIN konyvek k ON kol.konyvid = k.id
INNER JOIN olvasok o ON kol.olvasoid = o.id
WHERE kol.allapot = 'aktív'
ORDER BY kol.hatarido_datum;
```

### 15. Minden olvasó neve és kölcsönzéseinek száma (azokat is, akik még nem kölcsönöztek — 0-val).
```sql
SELECT o.nev, COUNT(kol.id) AS db
FROM olvasok o
LEFT JOIN kolcsonzesek kol ON o.id = kol.olvasoid
GROUP BY o.id, o.nev
ORDER BY db DESC;
```

> ⚠️ `LEFT JOIN` + `COUNT(kol.id)` adja a 0-t a sosem kölcsönzőkhöz.
> Ha `COUNT(*)` lenne, 1-et adna nekik (a `LEFT JOIN` üres sora is "egy sor").

### 16. Olyan könyvek, amelyeket még soha nem kölcsönöztek.
```sql
SELECT k.cim, k.szerzo
FROM konyvek k
LEFT JOIN kolcsonzesek kol ON k.id = kol.konyvid
WHERE kol.id IS NULL;
```

### 17. Késő kölcsönzések: olvasó neve, könyv címe, határidő.
```sql
SELECT o.nev, k.cim, kol.hatarido_datum
FROM kolcsonzesek kol
JOIN olvasok o ON kol.olvasoid = o.id
JOIN konyvek k ON kol.konyvid = k.id
WHERE kol.allapot = 'késik'
ORDER BY kol.hatarido_datum;
```

### 18. Melyik kategóriából hány kölcsönzés történt?
```sql
SELECT k.kategoria, COUNT(*) AS kolcsonzesek
FROM kolcsonzesek kol
JOIN konyvek k ON kol.konyvid = k.id
GROUP BY k.kategoria
ORDER BY kolcsonzesek DESC;
```

---

## 4. szint — összetett

### 19. A 3 legtöbbet kölcsönzött könyv.
```sql
SELECT k.cim, COUNT(*) AS kolcsonzesek_szama
FROM kolcsonzesek kol
JOIN konyvek k ON kol.konyvid = k.id
GROUP BY k.id, k.cim
ORDER BY kolcsonzesek_szama DESC
LIMIT 3;
```

### 20. Az olvasók átlagéletkora, akik kölcsönöztek már sci-fi könyvet.
```sql
SELECT ROUND(AVG(o.kor), 1) AS atlag_kor
FROM olvasok o
WHERE o.id IN (
    SELECT DISTINCT kol.olvasoid
    FROM kolcsonzesek kol
    JOIN konyvek k ON kol.konyvid = k.id
    WHERE k.kategoria = 'sci-fi'
);
```

### 21. Melyik város olvasói kölcsönöztek a legtöbb könyvet összesen?
```sql
SELECT o.varos, COUNT(*) AS osszes
FROM kolcsonzesek kol
JOIN olvasok o ON kol.olvasoid = o.id
GROUP BY o.varos
ORDER BY osszes DESC
LIMIT 1;
```

### 22. Olyan olvasók, akik az átlagnál idősebbek.
```sql
SELECT nev, kor
FROM olvasok
WHERE kor > (SELECT AVG(kor) FROM olvasok)
ORDER BY kor DESC;
```

---

## 5. szint — UPDATE / DELETE

> ⚠️ **MINDIG legyen `WHERE`!** Ennek hiánya = az egész tábla módosul.

### 23. Növelje 10%-kal a sci-fi könyvek árát.
```sql
UPDATE konyvek
SET ar = ar * 1.1
WHERE kategoria = 'sci-fi';
```

### 24. Az aktív kölcsönzéseket, amelyek határideje már elmúlt, állítsa "késik" állapotúra.
```sql
UPDATE kolcsonzesek
SET allapot = 'késik'
WHERE allapot = 'aktív' AND hatarido_datum < CURDATE();
```

### 25. Törölje a 2025 előtt visszahozott kölcsönzéseket.
```sql
DELETE FROM kolcsonzesek
WHERE allapot = 'visszahozva' AND kezdes_datum < '2025-01-01';
```

### 26. A 15-ös ID-jú könyv kategóriáját változtassa "horror"-ra.
```sql
UPDATE konyvek
SET kategoria = 'horror'
WHERE id = 15;
```

### 27. Növelje 500 forinttal minden 1900 előtti könyv árát.
```sql
UPDATE konyvek
SET ar = ar + 500
WHERE kiadas_ev < 1900;
```

### 28. Törölje azokat az olvasókat, akik még soha nem kölcsönöztek és 2023 után regisztráltak.
```sql
DELETE FROM olvasok
WHERE regisztracio_ev > 2023
  AND id NOT IN (SELECT DISTINCT olvasoid FROM kolcsonzesek);
```

> ⚠️ Idegen kulcs miatt csak akkor működik, ha az olvasónak tényleg nincs kölcsönzése.

---

## Quick patterns reference

| Kérdés mintája | Minta megoldás |
|---|---|
| "Hány X van Y-ban?" | `SELECT COUNT(*) FROM x WHERE feltetel` |
| "Listázd X-eket Y szerint" | `SELECT ... FROM ... WHERE ... ORDER BY ...` |
| "X-enként hány Y?" | `GROUP BY x; COUNT(*)` |
| "Csak olyan csoportok, ahol legalább N..." | `GROUP BY ... HAVING COUNT(*) >= N` |
| "Legtöbb / legkevesebb X-szel rendelkező Y" | `ORDER BY ... LIMIT 1` |
| "X amihez van/nincs Y" | `LEFT JOIN ... WHERE y.id IS NULL` |
| "Átlagnál nagyobb..." | `WHERE x > (SELECT AVG(x) FROM ...)` |
| "Frissítse X-et Y feltétellel" | `UPDATE ... SET ... WHERE ...` |

## Záró tipp

1. **Olvassa végig a feladatot, mielőtt írni kezd.**
2. **Az `UPDATE`/`DELETE` előtt írja meg ugyanazt `SELECT`-tel** — ha a `SELECT *` jó sorokat ad vissza, biztonságos a módosítás.
3. **Ellenőrizze a feladat által kért oszlopneveket** — ha `db`, ne `darab`-ot írjon.
4. **Alias-ok**: `k` = konyvek, `o` = olvasok, `kol` = kolcsonzesek — rövidebb, áttekinthetőbb.
