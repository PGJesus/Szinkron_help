# C# Cheat Sheet — Practical Exam

> Console app patterns. Copy, adapt, submit.

## Boilerplate

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;

namespace ExamApp
{
    class Program
    {
        static void Main(string[] args)
        {
            // your code here
        }
    }
}
```

If your template uses **top-level statements** (no `Main` visible), just write code straight in `Program.cs`.

---

## Console I/O

```csharp
// Output
Console.WriteLine("Hello");           // with newline
Console.Write("No newline");          // no newline
Console.WriteLine($"x = {x}");        // interpolation
Console.WriteLine($"{price:F2} Ft");  // 2 decimals

// Input
string name = Console.ReadLine();
int n = int.Parse(Console.ReadLine());
double d = double.Parse(Console.ReadLine());

// Safe parse (won't crash)
int.TryParse(Console.ReadLine(), out int n2);
```

### Decimal point trap (Hungarian locale)
If `double.Parse` crashes on `"3.14"`, force invariant culture:
```csharp
using System.Globalization;
double d = double.Parse("3.14", CultureInfo.InvariantCulture);
```

---

## Variables & types

```csharp
int     i = 42;
long    l = 100000000000L;
double  d = 3.14;
decimal m = 9.99m;          // money/precise
bool    b = true;
char    c = 'A';
string  s = "hello";
var     x = 5;              // compiler infers type
```

### Conversions
```csharp
int n = int.Parse("42");
string s = n.ToString();
int x = Convert.ToInt32("42");
double d = (double)n;       // cast
```

---

## Strings

```csharp
string s = "Hello World";
s.Length                    // 11
s.ToUpper() / s.ToLower()
s.Trim()                    // remove whitespace
s.Contains("Hello")         // true
s.StartsWith("He")
s.EndsWith("ld")
s.Replace("World", "C#")
s.Substring(6)              // "World"
s.Substring(0, 5)           // "Hello"
s.IndexOf("World")          // 6, or -1 if not found
s.Split(' ')                // ["Hello", "World"]
s.Split(';')                // for CSV
string.Join(", ", arr)      // joins array
string.IsNullOrEmpty(s)
string.IsNullOrWhiteSpace(s)
```

---

## Conditionals

```csharp
if (x > 0) { ... }
else if (x == 0) { ... }
else { ... }

// ternary
string result = (x > 0) ? "pos" : "non-pos";

// switch
switch (day) {
    case 1: Console.WriteLine("Mon"); break;
    case 2: Console.WriteLine("Tue"); break;
    default: Console.WriteLine("?"); break;
}
```

---

## Loops

```csharp
for (int i = 0; i < 10; i++) { ... }

foreach (string item in list) { ... }

int i = 0;
while (i < 10) { i++; }

do { ... } while (condition);

break;        // exit loop
continue;     // next iteration
```

---

## Arrays

```csharp
int[] arr = new int[5];                  // size 5, default 0
int[] arr2 = { 1, 2, 3, 4, 5 };          // literal
string[] names = new string[3];

arr.Length
Array.Sort(arr);
Array.Reverse(arr);

// 2D array
int[,] grid = new int[3, 4];
grid[1, 2] = 7;
```

---

## Lists (use these by default — easier than arrays)

```csharp
List<int> nums = new List<int>();
nums.Add(5);
nums.Add(3);
nums.Remove(5);              // removes first 5
nums.RemoveAt(0);            // removes index 0
nums.Count
nums.Contains(3)
nums.IndexOf(3)
nums.Sort();
nums.Reverse();
nums.Clear();

List<string> names = new List<string> { "Anna", "Béla" };
```

---

## Classes

```csharp
class Student
{
    // properties (auto)
    public string Name { get; set; }
    public int Age { get; set; }
    public double Grade { get; set; }

    // constructor
    public Student(string name, int age, double grade)
    {
        Name = name;
        Age = age;
        Grade = grade;
    }

    // method
    public bool IsAdult() => Age >= 18;

    // override ToString for nice printing
    public override string ToString()
    {
        return $"{Name} ({Age}) - {Grade}";
    }
}

// usage
Student s = new Student("Anna", 17, 4.5);
Console.WriteLine(s.Name);
Console.WriteLine(s);        // calls ToString
```

---

## File I/O ⭐ (very common on exams)

```csharp
using System.IO;

// READ all lines into array
string[] lines = File.ReadAllLines("data.txt");

// READ entire file as one string
string text = File.ReadAllText("data.txt");

// WRITE (overwrites)
File.WriteAllLines("out.txt", lines);
File.WriteAllText("out.txt", "hello");

// APPEND
File.AppendAllText("log.txt", "new line\n");

// Encoding (Hungarian chars — use UTF-8 if you see kérdőjelek)
File.ReadAllLines("data.txt", System.Text.Encoding.UTF8);
File.WriteAllLines("out.txt", lines, System.Text.Encoding.UTF8);
```

### Read file → List of objects (the classic pattern)

`students.txt`:
```
Anna;17;4.5
Béla;19;3.8
Cili;16;5.0
```

```csharp
List<Student> students = new List<Student>();
foreach (string line in File.ReadAllLines("students.txt", Encoding.UTF8))
{
    string[] parts = line.Split(';');
    string name = parts[0];
    int age = int.Parse(parts[1]);
    double grade = double.Parse(parts[2], CultureInfo.InvariantCulture);
    students.Add(new Student(name, age, grade));
}
```

### Skip header row
```csharp
string[] lines = File.ReadAllLines("data.csv");
for (int i = 1; i < lines.Length; i++) {     // start at 1
    string[] parts = lines[i].Split(';');
    // ...
}
```

---

## LINQ ⭐ (huge time saver)

```csharp
using System.Linq;

// Filter
var adults = students.Where(s => s.Age >= 18).ToList();

// Project (select specific fields)
var names = students.Select(s => s.Name).ToList();

// Sort
var sorted = students.OrderBy(s => s.Grade).ToList();
var desc   = students.OrderByDescending(s => s.Grade).ToList();
var multi  = students.OrderBy(s => s.Age).ThenBy(s => s.Name).ToList();

// Aggregates
int total      = nums.Sum();
double avg     = students.Average(s => s.Grade);
int max        = nums.Max();
int min        = nums.Min();
int count      = students.Count(s => s.Age > 18);

// First / Single / Any / All
var first = students.First(s => s.Age > 18);
var firstOrNull = students.FirstOrDefault(s => s.Age > 100);  // null if none
bool anyAdult = students.Any(s => s.Age >= 18);
bool allPass  = students.All(s => s.Grade >= 2);

// Group by
var byAge = students.GroupBy(s => s.Age);
foreach (var group in byAge) {
    Console.WriteLine($"Age {group.Key}: {group.Count()}");
}

// Distinct
var unique = nums.Distinct().ToList();
```

---

## Common exam patterns

### Find max/min by property
```csharp
Student best = students.OrderByDescending(s => s.Grade).First();
// or
Student best = students.First(s => s.Grade == students.Max(x => x.Grade));
```

### Count matches
```csharp
int n = students.Count(s => s.Grade >= 4.5);
Console.WriteLine($"Jó tanulók száma: {n}");
```

### Average of filtered group
```csharp
double avgAdult = students
    .Where(s => s.Age >= 18)
    .Average(s => s.Grade);
```

### Write filtered list to file
```csharp
var lines = students
    .Where(s => s.Grade >= 4.0)
    .Select(s => $"{s.Name};{s.Age};{s.Grade}");
File.WriteAllLines("kivalo.txt", lines, Encoding.UTF8);
```

### Read numbers separated by spaces on one line
```csharp
int[] nums = Console.ReadLine()
    .Split(' ')
    .Select(int.Parse)
    .ToArray();
```

### Sum / count with classic loop (if LINQ feels risky)
```csharp
int sum = 0, count = 0;
foreach (var s in students) {
    if (s.Grade >= 4.0) {
        sum += s.Age;
        count++;
    }
}
double avg = count > 0 ? (double)sum / count : 0;
```

---

## Try/catch (input validation)

```csharp
try {
    int n = int.Parse(Console.ReadLine());
}
catch (FormatException) {
    Console.WriteLine("Not a number");
}
catch (Exception ex) {
    Console.WriteLine($"Error: {ex.Message}");
}
```

---

## Methods

```csharp
static int Add(int a, int b) {
    return a + b;
}

static void PrintHello(string name) {
    Console.WriteLine($"Hello {name}");
}

// optional + default param
static int Multiply(int a, int b = 2) => a * b;
```

---

## Mini quick-reference

| Task | Code |
|---|---|
| Print | `Console.WriteLine(x);` |
| Read int | `int x = int.Parse(Console.ReadLine());` |
| Read file lines | `File.ReadAllLines("f.txt", Encoding.UTF8)` |
| Split CSV line | `line.Split(';')` |
| Sort list | `list.OrderBy(x => x.Field).ToList()` |
| Filter | `list.Where(x => x.F > 5).ToList()` |
| Count match | `list.Count(x => cond)` |
| Average | `list.Average(x => x.Field)` |
| Max by | `list.OrderByDescending(x => x.F).First()` |
| String contains | `s.Contains("x")` |
| To upper | `s.ToUpper()` |
| Length | `arr.Length` / `list.Count` / `s.Length` |
