# Default styles for Microsoft Excel

Microsoft Excel claims a default styles inside a *SpreadsheetML* document to render correctly the cell styles. `Beporsoft.TabularSheets` handles the initial styles using the class `ExcelStyleDefaults`.

## Default Fills

The two first *fill* nodes are reserved to two well known patterns

```
    <fills count="2">
        <fill>
            <patternFill patternType="none"/>
        </fill>
        <fill>
            <patternFill patternType="gray125"/>
        </fill>
        <!--Next fills-->
    </fills>
```

If the `<fills>` element does not contain the described nodes the cell style simply show an unexpected behavior
---

## Default Fonts

This requirement is not mandatory, but it is included by default by MsExcel.

```
    <fonts count="1">
        <font>
            <sz val="12"/>
            <name val="Calibri"/>
        </font>
    </fonts>
```