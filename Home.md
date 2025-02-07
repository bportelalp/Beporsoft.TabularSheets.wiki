

`Beporsoft.TabularSheets` allows you to create spreadsheets from your dotnet object collections quickly. You can export any of your `IEnumerable<T>` collections by simply selecting the properties you want in each column using delegates.

With `Beporsoft.TabularSheets`, you can quickly export to [Excel](https://github.com/bportelalp/Beporsoft.TabularSheets/wiki/1.-TabularSheet#export-to-ms-excel-spreadsheet), [CSV](https://github.com/bportelalp/Beporsoft.TabularSheets/wiki/1.-TabularSheet#export-to-csv) or even create formatted [Markdown tables](https://github.com/bportelalp/Beporsoft.TabularSheets/wiki/1.-TabularSheet#export-to-markdown-table) starting from `v1.4.0`.

`TabularSheet<T>` is the main class of the package. Represent a collection of `T` items which can be exported as spreadsheet document with the following structure:

* One single sheet with a configurable name.

   * Header: In the first row of the sheet, with the labels created during column configuration.

   * Rows: each row contains the information of each single item of the collection.

   * Columns: Each column contains the information selected of the object using a configured delegate function.

Moreover, you can use `TabularBook` to incorporate several sheets in the same excel file from different collections.


Use the sidebar to access to the contents about `Beporsoft.TabularSheets`

![Beporsoft.TabularSheets](https://github.com/bportelalp/Beporsoft.TabularSheets/blob/main/resources/icon/Beporsoft.TabularSheets.svg)