# TabularSheet

`TabularSheet<T>` is the main class to create a spreadsheet document, according to the [OpenXml Specification](https://www.ecma-international.org/publications-and-standards/standards/ecma-376/). It inherits from `TabularData<T>` which allow to populate the table with registers. It also contains the methods to give style and create the spreadsheet document as `Stream` or store in the filesystem.

## Properties
|              	|                                             	|
|--------------	|---------------------------------------------	|
| Title        	| Gets or sets the title of the current sheet 	|
| HeaderStyle  	| Gets the style of heading cells             	|
| BodyStyle 	| Gets the style of data cells                	|

## Methods
|                	|                                                 	|
|----------------	|-------------------------------------------------	|
| Create(string) 	| Create a spreadsheet document on the filesystem 	|
| Create(stream) 	| Create a spreadsheet document on the given Stream     |
| Create()       	| Create a spreadsheet document as MemoryStream   	|


# TabularData

`TabularData<T>` is the container of the registers, which implements `IList<T>` so the well-known methods such as `Add`, `Insert`, `Clear`, `Remove` etc. can be used to populate it with instances of `T`. In addition, it implements some methods to create the `TabularDataColum<T>` instances, responsible of configure the content of the colums.

## Properties
|             	|                                	|
|-------------	|--------------------------------	|
| Items       	| Gets the collection of items   	|
| Columns     	| Gets the collection of columns 	|
| Count       	| Gets the number of rows        	|
| ColumnCount 	| Gets the number of columns     	|

## Methods
|  |  |
|---|---|
| IList<T> Methods | All methods of the interface `IList<T>` to manipulate rows. See [IList<T> interface](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ilist-1?view=net-7.0) |
| AddColumn(Func<T, object>) | Adds a new column which display the information with the result of evaluating the given function |
| AddColumn(string, Func<T, object> | Adds a new column which display the information with the result of evaluating the given function and with the given title |
| RemoveColumn(TabularDataColumn<T>) | Remove the given column from the column collection |

# TabularDataColumn

`TabularDataColumn<T>` is the representation of the content of one column based on the type `T`. Instances of `TabularDataColumn<T>` are considered as childs of `TabularData<T>`, so they only have sense in the context of its parent `TabularData<T>`. For this reason, it is only allowed the creation of instances of this class from the parent `TabularData<T>` instance.

## Properties
|               |                                                                                                  |
|---------------|--------------------------------------------------------------------------------------------------|
| CellContent   | Gets or sets the function which will be evaluated to populate the cell for each row, each column |
| Title         | Gets the title of the column                                                                     |
| Index         | Gets the index of the column on the table                                                        |
| Owner         | Gets the TabularData parent which contains this TabularDataColumn                                |

## Methods
|                         |                                                                             |
|-------------------------|-----------------------------------------------------------------------------|
| SetTitle(string)        | Sets the the title of the column                                            |
| SetIndex(int)           | Sets the index of the column on the parent table and reorder the other ones |
| SetStyle(Style)         | Sets the Style applied to all the column (exclude header)                   |
| SetStyle(Action<Style>) | Sets the Style applied to all the column (exclude header)                   |

# TabularBook

`TabularBook` allow to merge more than one `TabularSheet<T>` into the same spreadsheet document.


## Properties
|             	|                                	|
|-------------	|--------------------------------	|
| Sheets        | Gets the collection of sheets  	|
| Count       	| Gets the number of rows        	|
| ColumnCount 	| Gets the number of columns     	|

## Methods
|  |  |
|---|---|
| IList<ITabularSheet> Methods | All methods of the interface `IList<ITabularSheet>` to manipulate rows. See [IList<T> interface](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ilist-1?view=net-7.0) |
| Create(string) 	| Create a spreadsheet document on the filesystem 	|
| Create(stream) 	| Create a spreadsheet document on the given Stream     |
| Create()       	| Create a spreadsheet document as MemoryStream   	|