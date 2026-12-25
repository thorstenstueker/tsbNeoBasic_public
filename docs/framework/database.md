# Databases

tsbNeoBasic contains the database **interface** – `Database`, `RowSet`/`RecordSet`,
`DatabaseRow`/`DatabaseRecord`, `DatabaseColumn`, `PreparedSQLStatement`, `DatabaseException` –
but **no database driver**. A driver is a set of tsbNeoBasic source files added to the project;
its database class is a subclass of `Database`, its results are subclasses of `RowSet`.

| Database | Driver | Class |
|---|---|---|
| SQLite (also encrypted) | **tsbDBsqlite** – the SQLite engine written in tsbNeoBasic, as source files (`coderelease/tsbDBsqlite/`) | `SQLiteDatabase` |
| PostgreSQL 15 or newer | **tsbPostgres** – protocol 3.0 over `TCPSocket`, as source files (`Connector/`) | `PostgreSQLDatabase` |
| MySQL / MariaDB | **tsbMySQL** – protocol 4.1 over `SSLSocket`, as source files (`Connector/`) | `MySQLCommunityServer` |
| Microsoft SQL Server 2012 or newer | **tsbMSSQL** – TDS 7.4 over `SSLSocket` (TLS through TDS 8.0), as source files (`Connector/`) | `MSSQLServerDatabase` |

The drivers come as [NeoBasic Adds](../adds/README.md#databases); their documentation there covers
the members of each driver (encryption, backup, notifications, large objects …). ODBC is not available.

Oracle is not supported, by decision: its network protocol is not publicly documented, and for security reasons we do not implement a driver for an undocumented interface.

Up to version 0.43.0 the drivers were built into the runtime. **Databases that version encrypted
cannot be opened by tsbDBsqlite** (another file format): decrypt them with a program built with
0.43.0 (`db.Decrypt`), then encrypt them again with tsbDBsqlite. Unencrypted SQLite files work
unchanged.

* [Database (common members)](#database-common-members)
* [RowSet and RecordSet](#rowset-and-recordset)
* [DatabaseColumn](#databasecolumn)
* [DatabaseRow and DatabaseRecord](#databaserow-and-databaserecord)
* [Prepared statements](#prepared-statements)
* [Transactions](#transactions)
* [Error handling: two styles](#error-handling-two-styles)
* [Writing a driver](#writing-a-driver)

```basic
Var db As New SQLiteDatabase            // from tsbDBsqlite
db.DatabaseFile = SpecialFolder.ApplicationData.Child("shop.sqlite")
If Not db.Connect Then
  Print "cannot open: " + db.ErrorMessage
End If
For Each row As DatabaseRow In db.SelectSQL("SELECT title, price FROM product WHERE price < ?", 10)
  Print row.Column("title").StringValue
Next
```

---

## Database (common members)

A driver's database class inherits these members from `Database` and implements them. Without
a driver (`New Database`) they only report it: the API 2 forms raise `DatabaseException`
"no database driver", the classic forms set `Error`, `ErrorCode` and `ErrorMessage`, and
`Connect` returns `False`.

| Member | Signature | Description |
|--------|-----------|-------------|
| SelectSQL | `Function SelectSQL(sql As String, ParamArray values As Variant) As RowSet` | Runs a query; the placeholders (`?` for SQLite, `$1` for PostgreSQL) are bound to `values`. Raises `DatabaseException` on error. |
| ExecuteSQL | `Sub ExecuteSQL(sql As String, ParamArray values As Variant)` | Runs a statement that returns no rows. Raises `DatabaseException` on error. |
| SQLSelect | `Function SQLSelect(sql As String) As RecordSet` | Classic form: returns `Nil` on error and sets `Error`/`ErrorMessage`. |
| SQLExecute | `Sub SQLExecute(sql As String)` | Classic form: sets `Error`/`ErrorMessage` on error. |
| AddRow | `Sub AddRow(table As String, row As DatabaseRow)` | Inserts a row built in code; raises on error. |
| InsertRecord | `Sub InsertRecord(table As String, row As DatabaseRow)` | Classic form of `AddRow`; sets `Error` on error. |
| Connect | `Function Connect() As Boolean` | Opens the database (the driver's properties say which). |
| Prepare | `Function Prepare(sql As String) As SQLitePreparedStatement` | A prepared statement (see below). |
| TableSchema | `Function TableSchema() As RecordSet` | One row per table (column `TableName`). |
| FieldSchema | `Function FieldSchema(table As String) As RecordSet` | One row per column: `ColumnName`, `FieldType`, `IsPrimary`, `NotNull`, `Length`. |
| BeginTransaction, CommitTransaction, RollbackTransaction | `Sub …()` | Transaction control (raise on error). |
| Commit, Rollback | `Sub …()` | Classic forms. |
| Close | `Sub Close()` | Closes the connection. |
| Error | `Property Error As Boolean` | The last operation failed. |
| ErrorMessage | `Property ErrorMessage As String` | Message of the last error. |
| ErrorCode | `Property ErrorCode As Integer` | Code of the last error. |

`FieldType` codes in `FieldSchema`: 19 integer, 5 text, 7 floating point, 12 Boolean,
10 date/time, 15 BLOB.

---

## RowSet and RecordSet

A `RowSet` is the result of a query. `RecordSet` is the classic name; it is a subclass of
`RowSet` with the same members. A result can be walked with `For Each` (every element is a
`DatabaseRow`) or with a cursor.

| Member | Signature | Description |
|--------|-----------|-------------|
| Column, Field | `Function Column(name As String) As DatabaseColumn` | Column of the current row by name. |
| ColumnAt | `Function ColumnAt(index As Integer) As DatabaseColumn` | By 0-based index. |
| IdxField | `Function IdxField(index As Integer) As DatabaseColumn` | By 1-based index (classic). |
| ColumnCount, FieldCount | `Function ColumnCount() As Integer` | Number of columns. |
| RowCount, RecordCount | `Function RowCount() As Integer` | Number of rows. |
| MoveToNextRow, MoveNext | `Sub MoveToNextRow()` | Next row. |
| MoveToPreviousRow, MovePrevious | `Sub MoveToPreviousRow()` | Previous row. |
| MoveToFirstRow, MoveFirst | `Sub MoveToFirstRow()` | First row. |
| MoveToLastRow, MoveLast | `Sub MoveToLastRow()` | Last row. |
| AfterLastRow, EOF | `Function AfterLastRow() As Boolean` | The cursor is past the last row. |
| BeforeFirstRow, BOF | `Function BeforeFirstRow() As Boolean` | The cursor is before the first row. |
| EditRow, Edit | `Sub EditRow()` | Starts changing the current row. |
| SaveRow, Update | `Sub SaveRow()` | Writes the changed columns back (drivers: for queries on a single table). |
| RemoveRow, DeleteRecord | `Sub RemoveRow()` | Deletes the current row from its table. |
| Close | `Sub Close()` | Releases the result. |

```basic
// cursor style with in-place editing
Var rs As RowSet = db.SelectSQL("SELECT * FROM product WHERE stock = 0")
While Not rs.AfterLastRow
  rs.EditRow
  rs.Column("stock").Value = 50       // restock
  rs.SaveRow
  rs.MoveToNextRow
Wend
rs.Close
```

---

## DatabaseColumn

| Member | Type | Description |
|--------|------|-------------|
| Name | `String` (read-only) | Column name. |
| Value | `Variant` | The value; assigning it during `EditRow` changes the row. |
| StringValue | `String` | As text. |
| IntegerValue, Int64Value | `Integer` | As integer. |
| DoubleValue | `Double` | As number. |
| CurrencyValue | `Currency` | As exact amount (the stored number rounded to four decimals). |
| BooleanValue | `Boolean` | As Boolean. |
| DateValue | `Date` | Parsed from SQL date text; `Nil` if the text is no date. |
| DateTimeValue | `DateTime` | Parsed from SQL date text; `Nil` if the text is no date. |
| BlobValue, NativeValue | `String` | Raw bytes. A string that is not valid UTF-8 (binary data) is stored as a BLOB, other strings as text. |
| PictureValue | `Picture` | Image stored as PNG/JPEG bytes; `Nil` if the bytes are no picture. |
| IsNull | `Function IsNull() As Boolean` | `True` for SQL NULL. |

Every typed value can be assigned as well: on a column of a `DatabaseRow`/`DatabaseRecord` it sets that column, during `Edit`/`EditRow` of a `RowSet` it changes the row that `Update`/`SaveRow` writes. `NativeValue` is read-only.

A `DatabaseColumn` also converts directly to `String`, `Integer`, `Double` and `Boolean`.
The typed properties can be assigned as well (`rs.Column("price").DoubleValue = 4.5`).

---

## DatabaseRow and DatabaseRecord

A `DatabaseRow` is a row built in code for `AddRow`, and also the element type when iterating
a RowSet. `DatabaseRecord` is the classic name for building rows (with typed setters).

| Member | Signature | Description |
|--------|-----------|-------------|
| Column | `Column(name As String)` get `DatabaseColumn` / assign `Variant` | Read a column, or set the value to insert. |
| ColumnAt | `Function ColumnAt(index As Integer) As DatabaseColumn` | By 0-based index. |
| ColumnCount | `Function ColumnCount() As Integer` | Number of columns. |
| LastColumnIndex | `Function LastColumnIndex() As Integer` | `ColumnCount - 1`. |
| IntegerColumn, Int64Column, DoubleColumn, CurrencyColumn, BooleanColumn, DateColumn | `Sub IntegerColumn(name As String, Assigns v As Integer)` … | Typed setters (DatabaseRecord). |
| PictureColumn | `Sub PictureColumn(name As String, Assigns p As Picture)` | Web projects: stores a picture. |

```basic
Var r As New DatabaseRow
r.Column("title") = "Pencil HB"
r.Column("price") = 0.8
r.Column("stock") = 400
db.AddRow("product", r)
```

---

## Prepared statements

`Prepare` returns the driver's statement class: a `SQLitePreparedStatement` (SQLite) or a
`PostgreSQLPreparedStatement`, which inherits from it. Values are passed when the statement runs, or
bound beforehand with `Bind` (0-based index of the `?` placeholder).

| Member | Signature | Description |
|--------|-----------|-------------|
| Bind | `Sub Bind(index As Integer, value As Variant)` | Binds a value. |
| Bind | `Sub Bind(index As Integer, value As Variant, type As Integer)` | Binds a value with a type (as `BindType`). |
| BindType | `Sub BindType(index As Integer, type As Integer)` | The value at `index` is sent as this type (`SQLITE_BLOB` sends text as a BLOB, `SQLITE_INTEGER` turns `"42"` into 42 …). Without it the type follows the value. |
| SelectSQL | `Function SelectSQL(ParamArray values As Variant) As RowSet` | Runs the query; raises on error. |
| ExecuteSQL | `Sub ExecuteSQL(ParamArray values As Variant)` | Runs the statement; raises on error. |
| SQLSelect, SQLExecute | – | Classic forms (no exception, `db.Error` is set). |

Type constants: `SQLITE_NULL`, `SQLITE_BLOB`, `SQLITE_BOOLEAN`, `SQLITE_DOUBLE`,
`SQLITE_INTEGER`, `SQLITE_INT64`, `SQLITE_TEXT`.

If values are passed to `SelectSQL`/`ExecuteSQL`, they are used instead of the bound ones.

```basic
Var ps As SQLitePreparedStatement = db.Prepare("UPDATE product SET price = ? WHERE id = ?")
Var ids() As Integer = Array(3, 8, 11)
For Each id As Integer In ids
  ps.ExecuteSQL(1.99, id)
Next

Var q As SQLitePreparedStatement = db.Prepare("SELECT title FROM product WHERE title LIKE ?")
q.Bind(0, "Note%")
Var found As RowSet = q.SelectSQL
```

---

## Transactions

```basic
db.BeginTransaction
Try
  db.ExecuteSQL("UPDATE account SET balance = balance - ? WHERE id = ?", 50, 1)
  db.ExecuteSQL("UPDATE account SET balance = balance + ? WHERE id = ?", 50, 2)
  db.CommitTransaction
Catch e As DatabaseException
  db.RollbackTransaction
  Print "transfer failed: " + e.Message
End Try
```

---

## Error handling: two styles

* The 2019r2 methods (`SelectSQL`, `ExecuteSQL`, `AddRow`, the `…Transaction` methods and
  the driver's own, such as `CreateDatabase` and `Encrypt`) **raise `DatabaseException`** on error. The exception's
  `Message` and `ErrorNumber` hold the message and code of the database.
* The classic methods (`SQLSelect`, `SQLExecute`, `InsertRecord`, `Commit`, `Rollback`) do not
  raise; check `db.Error` and `db.ErrorMessage` after each call.

```basic
db.SQLExecute("DELETE FROM product WHERE id = 99")
If db.Error Then Print "delete failed: " + db.ErrorMessage
```

---

## Writing a driver

The framework reads a `RowSet` – in `For Each`, in report data (`PDFDocument.Data`,
`XLSXWorkbook.Data`, `DOCXDocument.Data`), `XLSXSheet.WriteRowSet`, `DOCXDocument.AddTable`
and `DOCXTemplate.AddRows` – only through members a subclass overrides: `RowCount`,
`ColumnCount`, `ColumnAt`, `MoveToFirstRow` and `MoveToNextRow`. Afterwards the cursor stands
on the last row read. A minimal result in memory:

```basic
Class MemRows Inherits RowSet
  Private Property mNames() As String
  Private Property mValues() As Variant
  Private Property mPos As Integer
  Function ColumnCount() As Integer
    Return mNames.Ubound + 1
  End Function
  Function RowCount() As Integer
    Return (mValues.Ubound + 1) \ (mNames.Ubound + 1)
  End Function
  Function ColumnAt(index As Integer) As DatabaseColumn
    Var r As New DatabaseRow
    r.Column(mNames(index)) = mValues(mPos * (mNames.Ubound + 1) + index)
    Return r.Column(mNames(index))
  End Function
  Sub MoveToFirstRow()
    mPos = 0
  End Sub
  Sub MoveToNextRow()
    mPos = mPos + 1
  End Sub
  Function AfterLastRow() As Boolean
    Return mPos >= RowCount
  End Function
End Class
```

`Column(name)`, `Field`, `IdxField`, `FieldCount`, `RecordCount`, `MoveNext`, `EOF` and `BOF`
go through these members as well. `EditRow`/`SaveRow`/`RemoveRow` raise `DatabaseException`
unless the subclass implements them.
