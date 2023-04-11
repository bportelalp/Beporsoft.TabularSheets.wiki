# Default styles for Microsoft Excel

During the development of `Beporsoft.TabularSheets` it was detected an unexpected behavior regarding to stylesheet between *LibreOffice* and *MS Excel*. When severalborders and fill colors are applied to cells, *LibreOffice* renders it as expected but in *MS Excel* the behavior was unexpected. In this [post](https://stackoverflow.com/questions/42775355/openxml-having-trouble-coloring-cells) you can see an example of this and according to [naspinski](https://stackoverflow.com/users/14777/naspinski) it is not well documented the predefined values.

Microsoft Excel claims default styles inside a *SpreadsheetML* document to render correctly the cell styles. `Beporsoft.TabularSheets` handles the initial styles using the class `ExcelStyleDefaults`, which is not exposed out of the assembly.

The default styles required to a basic `<styleSheet>` node have been defined exploring the one empty *SpreadsheetML* document saved with *MS Excel*.

## Default Fills

The two first `<fill>` nodes are reserved to the following

```xml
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


## Default Fonts

This requirement is not mandatory, but it is included by default by MsExcel.

```xml
    <fonts count="1">
        <font>
            <sz val="12"/>
            <name val="Calibri"/>
        </font>
    </fonts>
```

## Borders

The first `<border>` child node of `<borders>` must be the default one, that is no border. But if it is not explicity declared, the next ones will not be correctly interpreted.

```xml
    <borders count="1">
        <border>
            <left/>
            <right/>
            <top/>
            <bottom/>
            <diagonal/>
        </border>
        <!--More borders-->
    </borders>
```