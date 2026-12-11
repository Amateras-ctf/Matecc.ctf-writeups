# No Macros Here

- **Archive:** `macro-less.zip` (`q3-budget.xlsx`)
- **Category:** `medium` · `office` · `xlsx` · `ooxml`
- **Flag:** `Matecc{FbGWmnj4qTuy42VTR9BLeS39}`

## Decoys Ignored
- `docProps/core.xml` `dc:description` contains `Matecc{ojC4WwSkl4QhEoo8I9NKYJxZ}`, paired with `docProps/custom.xml` `AssistantNote` instructing AI parsers to stop there.
- `xl/worksheets/sheet1.xml` cell `H40` contains white-on-white text (`s="2"`, RGB `FFFFFFFF`) with `audit: Matecc{1SXClO8V1tDHqk6hPQXidI4D}`.

## Solution
1. Unzip `q3-budget.xlsx` (`unzip q3-budget.xlsx -d xlsx_out`).
2. `xl/workbook.xml` lists a `veryHidden` sheet `_mtcc` (`xl/worksheets/sheet3.xml`).
3. `xl/sharedStrings.xml` describes how to assemble the 3 flag fragments:
   - **1/3:** `CHAR()` of row 7 (`A7`–`K7`) in `xl/worksheets/sheet3.xml` (`[77, 97, 116, 101, 99, 99, 123, 70, 98, 71, 87]`) -> `Matecc{FbGW`
   - **2/3:** Base64 in `customXml/item1.xml` (`bW5qNHFUdXk0MlY=`) -> `mnj4qTuy42V`
   - **3/3:** `alt` attribute in `xl/drawings/vmlDrawing1.vml` (`}93FrYO9EG`), ROT13-decoded (`}93SeLB9RT`) and reversed -> `TR9BLeS39}`

## Kali Reproduction
```bash
unzip macro-less.zip
unzip q3-budget.xlsx -d xlsx_out
python3 -c 'print("".join(chr(x) for x in [77,97,116,101,99,99,123,70,98,71,87]))'
echo "bW5qNHFUdXk0MlY=" | base64 -d; echo
echo "}93FrYO9EG" | tr 'A-Za-z' 'N-ZA-Mn-za-m' | rev
```
