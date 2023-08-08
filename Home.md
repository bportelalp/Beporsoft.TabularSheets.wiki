`TabularSheet<T>` is the main class of the package. Represent a collection of `T` items which can be exported as spreadsheet document with the following structure:

* One single sheet with a configurable name.

   * Header: In the first row of the sheet, with the labels created during column configuration.

   * Rows: each row contains the information of each single item of the collection.

   * Columns: Each column contains the information selected of the object using a configured delegate function.

Use the sidebar to access to the contents about `Beporsoft.TabularSheets`