# Exam Day Gotchas

> Concrete things to watch for based on the sample exam materials.

## C# — Bugs in the sample `villanyautok` code

The sample solution has 5 issues that would lose points. Don't repeat them.

### 1. Separator must match the task description

```csharp
// ❌ The sample uses '#' but the task says:
//    "Az adatokat pontosvessző választja el egymástól"
//    Example: "Model 3;Tesla;2017;491;14,4"
string[] d = sor.Split('#');

// ✅ Match the actual delimiter
string[] d = sor.Split(';');
```

### 2. Encoding must be UTF-8 (not Default)

```csharp
// ❌ Encoding.Default = system locale (e.g. Windows-1252 on HU Windows)
File.ReadAllLines("villanyautok.txt", Encoding.Default);

// ✅ Task explicitly says: "ügyelve az UTF-8 kódolásra"
File.ReadAllLines("villanyautok.txt", Encoding.UTF8);
```

### 3. Decimal parsing — handle Hungarian comma robustly

```csharp
using System.Globalization;

// ❌ Fragile — works only if the system locale uses ',' as decimal
Fogyasztas = double.Parse(d[4].Replace('.', ','));

// ✅ Option A: normalize to dot + invariant culture
Fogyasztas = double.Parse(d[4].Replace(',', '.'), CultureInfo.InvariantCulture);

// ✅ Option B: explicit Hungarian culture
Fogyasztas = double.Parse(d[4], new CultureInfo("hu-HU"));
```

### 4. Filename must match EXACTLY

```csharp
// ❌ Task says hatotekony.md (could be a typo for "hatékony", but match the task!)
new StreamWriter("hatekony.md", false, Encoding.UTF8);

// ✅
new StreamWriter("hatotekony.md", false, Encoding.UTF8);
```

> Auto-graders check filenames literally. `hatekony` ≠ `hatotekony` ≠ `hatékony`.

### 5. Numeric format string

```csharp
// ❌ "0.1" — the '1' is a literal character, output is wrong
$"{a.Fogyasztas:0.1}"

// ✅ Use F1 (fixed-point, 1 decimal) or 0.0 (custom)
$"{a.Fogyasztas:F1}"     // "14,4" in HU locale, "14.4" in invariant
$"{a.Fogyasztas:0.0}"    // same idea

// To force a specific decimal separator:
a.Fogyasztas.ToString("F1", CultureInfo.InvariantCulture)   // "14.4"
a.Fogyasztas.ToString("F1", new CultureInfo("hu-HU"))       // "14,4"
```

### Bonus: writing the Markdown table from the task

```csharp
using (var sw = new StreamWriter("hatotekony.md", false, Encoding.UTF8))
{
    sw.WriteLine("| Modell | Gyártó | Fogyasztás |");
    sw.WriteLine("| :--- | :---: | :---: |");

    var hatekonyak = autok.Where(a => a.Fogyasztas < 15.0);
    foreach (var a in hatekonyak)
    {
        sw.WriteLine($"| {a.Modell} | {a.Gyarto} | {a.Fogyasztas:F1} |");
    }
}
```

---

## Web — what the sample shows you

The sample `index.html` + `navigacio.css` already match **every** item in the task list. Patterns to copy:

### HTML template structure
```html
<!DOCTYPE html>
<html lang="hu">                                       <!-- task 2 -->
<head>
    <meta charset="UTF-8">                             <!-- task 2 -->
    <link rel="stylesheet" href="navigacio.css">       <!-- task 3 -->
    <title>Navigáció és térképek</title>               <!-- task 4 -->
</head>
<body>
    <header>
        <h1>Navigáció és térképek</h1>                 <!-- task 5 -->
    </header>
    <main>
        <div class="card kek">...</div>                <!-- alternating -->
        <div class="card">...</div>
        ...
    </main>
</body>
</html>
```

### Card with image (from task table)
```html
<div class="card kek">
    <h2>Ősi tájékozódás</h2>
    <p>...</p>
    <img src="iranytu.jpg" alt="Réz iránytű a térképen">
</div>
```

### Form with range
```html
<input type="range" id="ar" min="38" max="65"
       oninput="document.getElementById('arErtek').textContent = this.value">
<span id="arErtek">38</span>
<button onclick="szamol()">Kalkuláció</button>
```

### The JS calculation function
```javascript
function szamol() {
    var szeles = parseFloat(document.getElementById("szeles").value);
    var magas  = parseFloat(document.getElementById("magas").value);
    var ar     = parseFloat(document.getElementById("ar").value);

    var terulet     = szeles * magas / 10000;
    var koltseg     = ar;
    var osszkoltseg = terulet * ar;

    document.getElementById("terulet").innerHTML = "Terület: " + terulet + " dm²";
    document.getElementById("koltseg").innerHTML = "Egységár: " + koltseg;
    document.getElementById("vegso").innerHTML   = "Összköltség: " + osszkoltseg;
}
```

### CSS patterns that score points
```css
header {
    background-image: url("navigacio_fejlec.jpg");      /* task 13a */
}
h2 {
    font-weight: bold;
    color: #1a3c34;                                      /* task 13b */
}
p {
    text-align: justify;                                 /* task 13c */
}
@media (max-width: 800px) {
    main { width: 100%; }
    .card { width: 100%; }                               /* task 13d */
}
@keyframes forog {
    from { transform: rotateY(0deg); }
    to   { transform: rotateY(360deg); }
}
.card img:hover {
    animation: forog 3s linear;                          /* task 13e */
}
a:any-link {
    font-style: italic;
    text-decoration: none;                               /* task 13f */
}
.kek, .szamolas {
    background-color: #fde8d4;                           /* task 13g */
}
```

---

## SQL — quick fire reminders

```sql
-- ALWAYS write SELECT version of UPDATE/DELETE first to verify
SELECT * FROM kolcsonzesek WHERE allapot = 'aktív' AND hatarido_datum < CURDATE();
-- Then convert:
UPDATE kolcsonzesek SET allapot = 'késik'
WHERE allapot = 'aktív' AND hatarido_datum < CURDATE();

-- LEFT JOIN to find "never X"
SELECT k.* FROM konyvek k
LEFT JOIN kolcsonzesek kol ON k.id = kol.konyvid
WHERE kol.id IS NULL;

-- Top N
SELECT ... ORDER BY x DESC LIMIT 3;

-- "Per X, only groups with..."
GROUP BY x HAVING COUNT(*) >= N;
```

---

## Final exam discipline

Before you submit, run through each numbered sub-task and tick it off:

- [ ] Every filename matches the task exactly
- [ ] Every encoding is UTF-8 where the task mentions it
- [ ] Every delimiter matches the data file
- [ ] Every method/variable name matches what the task asks for (e.g. `szamol()`, not `kalkulal()`)
- [ ] Every output format matches the spec (`[Gyártó] Modell (Év) - Hatótáv: XXX km`)
- [ ] UPDATE/DELETE statements always have a WHERE clause
- [ ] HTML has `lang="hu"`, `charset="UTF-8"`, `<title>`, `<link>` to CSS
- [ ] Save your work / commit frequently
