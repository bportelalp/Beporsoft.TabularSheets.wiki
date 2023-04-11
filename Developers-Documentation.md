# Default styles for Microsoft Excel

Microsoft Excel claims a default styles inside a *SpreadsheetML* document to render correctly the cell styles.

* *Font*: The first section is *Calibri*, 1

## Fills

The two first *fill* indexes is reserved to two well known patterns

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