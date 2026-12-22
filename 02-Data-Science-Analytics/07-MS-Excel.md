# MS Excel Notes

## 1. Introduction
Microsoft Excel is a spreadsheet program used to store, calculate, analyse and visualise data.

**Uses:** budgets, accounts, marksheets, attendance, inventory, reports and dashboards.

| Extension | Meaning |
|---|---|
| .xlsx | Standard workbook |
| .xlsm | Workbook with macros |
| .xlsb | Binary workbook (good for large files) |
| .xltx | Template |
| .csv | Plain text, comma-separated, one sheet only |

## 2. Interface
- **Title bar:** shows the file name.
- **Quick Access Toolbar:** Save, Undo, Redo.
- **Ribbon:** Home, Insert, Page Layout, Formulas, Data, Review, View.
- **Name Box:** shows the active cell address.
- **Formula Bar:** shows or edits cell contents.
- **Sheet tabs:** switch between worksheets.
- **Status bar:** shows Sum, Average and Count of the selection.

## 3. Workbooks, Sheets and Cells
- A **workbook** is the file; it contains **worksheets**.
- A sheet has **1,048,576 rows** and **16,384 columns** (A to XFD).
- A **cell** is where a row and column meet, e.g. `B5`.
- A **range** is a group of cells, e.g. `A1:C10`.
- Right-click a sheet tab to Insert, Delete, Rename, Move, Copy or Hide.

## 4. Data Entry and Editing
- Data types: text, numbers, dates/times, TRUE/FALSE and formulas.
- `Enter` moves down, `Tab` moves right, `F2` edits a cell.
- **AutoFill:** drag the fill handle to continue a series.
- **Flash Fill (`Ctrl+E`):** fills data by following your pattern.
- **Paste Special (`Ctrl+Alt+V`):** paste values, formats, formulas or transpose.
- **Find / Replace:** `Ctrl+F` / `Ctrl+H`.

## 5. Formatting
- **Font:** style, size, bold, colour, fill, borders.
- **Alignment:** horizontal, vertical, Wrap Text, Merge & Center.
- **Number formats:** General, Number, Currency, Accounting, Date, Time, Percentage, Text, Custom.
- **Custom formats:** `0.00`, `#,##0`, `dd-mmm-yyyy`, `00000`.
- **Conditional Formatting:** highlight rules, data bars, colour scales, icon sets.
- **Freeze Panes (View tab):** keeps headings visible.

## 6. Formulas and Cell References
Every formula starts with `=`.

| Operator | Meaning | Example |
|---|---|---|
| + - * / | Arithmetic | `=A1+B1` |
| ^ | Power | `=A1^2` |
| & | Join text | `=A1&" "&B1` |
| = <> > < >= <= | Comparison | `=A1>=40` |

**Order:** brackets, negation, %, ^, * /, + -, &, comparison.

| Reference (press F4) | Example | When copied |
|---|---|---|
| Relative | `A1` | Row and column change |
| Absolute | `$A$1` | Nothing changes |
| Mixed | `$A1` or `A$1` | One part stays fixed |

**Other sheet:** `=Sheet2!A1`

## 7. Functions

### Math and Statistics
```excel
=SUM(A1:A10)
=AVERAGE(A1:A10)
=MIN(A1:A10)
=MAX(A1:A10)
=COUNT(A1:A10)        counts numbers
=COUNTA(A1:A10)       counts non-empty cells
=COUNTBLANK(A1:A10)
=ROUND(A1,2)
=SUMIF(A1:A10,"Pen",B1:B10)
=SUMIFS(C1:C10,A1:A10,"Pen",B1:B10,">5")
=COUNTIF(A1:A10,">50")
=AVERAGEIF(A1:A10,">0")
=RANK.EQ(A1,$A$1:$A$10)
```

### Logical
```excel
=IF(A1>=40,"Pass","Fail")
=IFS(A1>=75,"A",A1>=60,"B",A1>=40,"C",TRUE,"F")
=AND(A1>40,B1>40)
=OR(A1>40,B1>40)
=NOT(A1>40)
=IFERROR(A1/B1,0)
```

### Text
```excel
=LEFT(A1,3)
=RIGHT(A1,3)
=MID(A1,2,4)
=LEN(A1)
=UPPER(A1)
=LOWER(A1)
=PROPER(A1)
=TRIM(A1)
=CONCAT(A1,B1)
=TEXTJOIN(", ",TRUE,A1:A5)
=SUBSTITUTE(A1,"old","new")
=TEXT(A1,"dd-mm-yyyy")
```

### Date and Time
```excel
=TODAY()
=NOW()
=DATE(2026,12,22)
=DAY(A1)
=MONTH(A1)
=YEAR(A1)
=DATEDIF(A1,B1,"y")
=NETWORKDAYS(A1,B1)
=EDATE(A1,3)
```

### Lookup
```excel
=VLOOKUP(E1,A2:C10,3,FALSE)
=HLOOKUP(E1,A1:J3,2,FALSE)
=XLOOKUP(E1,A2:A10,C2:C10,"Not found")
=INDEX(C2:C10,MATCH(E1,A2:A10,0))
```
- VLOOKUP searches the first column and returns from columns to its right.
- XLOOKUP works in any direction (Microsoft 365, Excel 2021 or later).

### Dynamic Arrays (Microsoft 365, Excel 2021 or later)
```excel
=UNIQUE(A2:A20)
=SORT(A2:C20,2,-1)
=FILTER(A2:C20,B2:B20>50,"None")
=SEQUENCE(10)
```

### Financial
```excel
=PMT(8%/12,60,-500000)     monthly loan payment
=FV(7%/12,120,-5000)       future value of monthly saving
```

## 8. Sorting, Filtering and Tables
- **Sort:** Data > Sort.
- **Filter:** `Ctrl+Shift+L`.
- **Table:** `Ctrl+T`. Auto-expands, adds banded rows, a total row and names such as `=SUM(Sales[Amount])`.

## 9. Data Tools
- **Data Validation:** drop-down lists and input limits.
- **Text to Columns:** split one column into several.
- **Remove Duplicates:** delete repeated rows.
- **Consolidate:** combine data from several ranges.
- **Power Query:** import and clean data.
- **Named ranges:** type a name in the Name Box.

## 10. Charts
Select data, then **Insert > Charts** (`Alt+F1` for a quick chart).

| Chart | Best for |
|---|---|
| Column / Bar | Comparing categories |
| Line | Trends over time |
| Pie / Doughnut | Parts of a whole |
| Scatter | Relationship between two numbers |
| Area | Size of change over time |
| Combo | Two measures with different scales |

**Sparklines** are tiny charts inside a cell.

## 11. PivotTables
1. Give every column a heading.
2. Select the data, then **Insert > PivotTable**.
3. Drag fields to **Rows, Columns, Values, Filters**.
4. Right-click > **Refresh** after data changes.

Use **Slicers** for clickable filters and **PivotCharts** for visuals.

## 12. What-If Analysis
- **Goal Seek:** finds the input for a target result.
- **Scenario Manager:** compares sets of values.
- **Data Table:** shows results for many inputs.
- **Solver (add-in):** optimises with constraints.

## 13. Protection and Printing
- **Protect Sheet / Workbook:** Review tab.
- **Password:** File > Info > Protect Workbook > Encrypt with Password.
- **Print setup:** Page Layout > Print Area, Orientation, Margins.
- **Repeat headings:** Page Layout > Print Titles.

## 14. Macros
1. View > Macros > Record Macro.
2. Perform the steps, then Stop Recording.
3. Save as `.xlsm`.

```vb
Sub Greet()
    Range("A1").Value = "Hello"
    Range("A1").Font.Bold = True
End Sub
```
`Alt+F11` opens the VBA editor. Only enable macros from trusted sources.

## 15. Shortcuts (Windows)

| Shortcut | Action |
|---|---|
| Ctrl+N / O / S | New / Open / Save |
| Ctrl+C / X / V | Copy / Cut / Paste |
| Ctrl+Z / Y | Undo / Redo |
| Ctrl+Arrow | Jump to edge of data |
| Ctrl+Shift+Arrow | Select to edge of data |
| Ctrl+1 | Format Cells |
| Ctrl+; | Insert today's date |
| Ctrl+D / R | Fill down / right |
| Alt+= | AutoSum |
| Alt+Enter | New line in a cell |
| Shift+F11 | New sheet |
| Ctrl+PgUp / PgDn | Switch sheets |

## 16. Common Errors

| Error | Cause |
|---|---|
| ##### | Column too narrow, or negative date/time |
| #DIV/0! | Division by zero or empty cell |
| #N/A | Value not found |
| #NAME? | Misspelled function or missing quotes |
| #REF! | Referenced cell was deleted |
| #VALUE! | Wrong data type |
| #NUM! | Invalid number |
| #NULL! | Incorrect range operator |
| #SPILL! | Cells block a dynamic array result |

## 17. Practice Exercises
1. Make a marksheet with Total, Average, Grade and Rank.
2. Create a monthly budget with a pie chart.
3. Build a price lookup using XLOOKUP or VLOOKUP.
4. Add a drop-down list for Department.
5. Summarise sales by region with a PivotTable.