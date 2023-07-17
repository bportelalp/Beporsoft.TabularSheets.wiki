# Introduction

`TabularSheet<T>` is the main class of the package. Represent a collection of `T` items which can be exported as spreadsheet document with the following structure:

* One single sheet with a configurable name.

   * Header: In the first row of the sheet, with the labels created during column configuration.

   * Rows: each row contains the information of each single item of the collection.

   * Columns: Each column contains the information selected of the object using a configured delegate function.

# Basic usage

The following is an example to export a collection of `Product` instances

```csharp
public class Product
{
    public Guid Id { get; set; }
    public string Name { get; set; }
    public double PricePerUnit { get; set; }
    public string Units { get; set; }
    public string Vendor { get; set; }
    public DateTime LastPriceUpdate { get; set; }
}
```

Given a collection of items, a spreadsheet document can be created as follows.

```csharp
List<Product> products = GetProducts();

TabularSheet<Product> table = new(products);

// Title
table.Title = "List of products";

// Select column content
table.AddColumn("Article", p => p.Name);
table.AddColumn("Vendor", p => p.Vendor);
table.AddColumn("Cost per unit", p => p.PricePerUnit);
table.AddColumn("Units", p => p.Units.ToUpper());
table.AddColumn("Last price update", p => p.LastPriceUpdate.ToString(CultureInfo.CurrentCulture.DateTimeFormat.ShortDatePattern));

// Apply some style
table.HeaderStyle.Border.Bottom = BorderStyle.BorderType.Thin;
table.HeaderStyle.Font.Font = "Cascadia Code";
table.HeaderStyle.Font.Color = Color.Blue;

// Export
table.Create("ProductList.xlsx");
```

# Package types

## TabularSheet

`TabularSheet<T>` is the main class to create a spreadsheet document, according to the [OpenXml Specification](https://www.ecma-international.org/publications-and-standards/standards/ecma-376/). It inherits from `TabularData<T>` which allow to populate the table with registers. It also contains the methods to give style and create the spreadsheet document as `Stream` or store in the filesystem.

### Properties
|              	|                                             	|
|--------------	|---------------------------------------------	|
| Title        	| Gets or sets the title of the current sheet 	|
| HeaderStyle  	| Gets the style of heading cells             	|
| BodyStyle 	| Gets the style of data cells                	|

### Methods
|                	|                                                 	|
|----------------	|-------------------------------------------------	|
| Create(string) 	| Create a spreadsheet document on the filesystem 	|
| Create()       	| Create a spreadsheet document as MemoryStream   	|


## TabularData

`TabularData<T>` is the container of the registers, which implements `IList<T>` so the well-known methods such as `Add`, `Insert`, `Clear`, `Remove` etc. can be used to populate it with instances of `T`. In addition, it implements some methods to create the `TabularDataColum<T>` instances, responsible of configure the content of the colums.

### Properties
|             	|                                	|
|-------------	|--------------------------------	|
| Items       	| Gets the collection of items   	|
| Columns     	| Gets the collection of columns 	|
| Count       	| Gets the number of rows        	|
| ColumnCount 	| Gets the number of columns     	|

### Methods
|  |  |
|---|---|
| IList<T> Methods | All methods of the interface `IList<T>` to manipulate rows. See [IList<T> interface](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ilist-1?view=net-7.0) |
| AddColumn(Func<T, object>) | Adds a new column which display the information with the result of evaluating the given function |
| AddColumn(string, Func<T, object> | Adds a new column which display the information with the result of evaluating the given function and with the given title |
| RemoveColumn(TabularDataColumn<T>) | Remove the given column from the column collection |

## TabularDataColumn

`TabularDataColumn<T>` is the representation of the content of one column based on the type `T`. Instances of `TabularDataColumn<T>` are considered as childs of `TabularData<T>`, so they only have sense in the context of its parent `TabularData<T>`. For this reason, it is only allowed the creation of instances of this class from the parent `TabularData<T>` instance.

### Properties
|               |                                                                                                  |
|---------------|--------------------------------------------------------------------------------------------------|
| ColumnContent | Gets or sets the function which will be evaluated to populate the cell for each row, each column |
| Title         | Gets the title of the column                                                                     |
| ColumnIndex   | Gets the index of the column on the table                                                        |
| Owner         | Gets the TabularData parent which contains this TabularDataColumn                                |

### Methods
|                         |                                                                             |
|-------------------------|-----------------------------------------------------------------------------|
| SetTitle(string)        | Sets the the title of the column                                            |
| SetIndex(int)           | Sets the index of the column on the parent table and reorder the other ones |
| SetStyle(Style)         | Sets the Style applied to all the column (exclude header)                   |
| SetStyle(Action<Style>) | Sets the Style applied to all the column (exclude header)                   |

# Styling cells

## Customizable items
WIP

### Table Header
WIP

### Table Body
WIP

## Customizable styles
WIP

### Font Style
WIP

### Fill Style
WIP

### Border Style
WIP