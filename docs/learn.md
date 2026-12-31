# Learn programming with tsbNeoBasic

For people who have never written a program. Eight short steps lead from one line of text to a
window with a list that remembers its contents. Each step is a small program that you can run and
change. You cannot break anything: when a program has a mistake, tsbNeoBasic names the line and says
what to do.

You need the installed IDE ([Getting started](getting-started.md#1-installation)) and about ten
minutes for each step. The finished programs are in the folder `examples/learn` of the source code;
typing them yourself teaches more.

**How to do a step:** choose **File → New project → Console project**, give it a name, click
**Create**. In the project tree on the left open `App`, and there `Run`. Write the lines between
`Handles Function Run` and `End Function` there. Press **F5**: the program is built and started, and
what it prints appears at the bottom.

## Step 1: Say hello

```basic
Class App Inherits ConsoleApplication
  Handles Function Run(args() As String) As Integer
    Print "Hello!"
    Print "This is my first program."
    Return 0
  End Function
End Class
```

`Print` writes a line. A text stands between quotes. The computer goes through the lines from top to
bottom. `Return 0` ends the program and says that everything went well.

It prints:

```text
Hello!
This is my first program.
```

*Try it:* print your own name. Leave out a quote and press F5: read what the message says.

## Step 2: Remember something

```basic
Class App Inherits ConsoleApplication
  Handles Function Run(args() As String) As Integer
    ' a name for a text, a whole number and a number with decimals
    Dim fruit As String = "apples"
    Dim count As Integer = 6
    Dim price As Double = 0.35

    Dim total As Double = count * price
    Print Str(count) + " " + fruit + " cost " + Format(total, "0.00")

    ' the value of a variable can change
    count = count + 4
    Print "Now there are " + Str(count)
    Return 0
  End Function
End Class
```

A **variable** is a name for a value. `Dim count As Integer = 6` reads: there is something called
`count`, it is a whole number, and now it is 6. The word after `As` is the **type**:

| Type | For | Example |
|---|---|---|
| `String` | text | `"apples"` |
| `Integer` | whole numbers | `6` |
| `Double` | numbers with decimals, written with a point | `0.35` |
| `Boolean` | yes or no | `True`, `False` |

`*` multiplies, `/` divides. `+` adds numbers and joins texts. A number and a text cannot be joined
directly: `Str(count)` makes a text of the number, `Format(total, "0.00")` one with two decimals.
A line that begins with `'` is a **comment**: a note for people, the computer skips it.

It prints:

```text
6 apples cost 2.10
Now there are 10
```

*Try it:* add a second fruit and print what both cost together.

## Step 3: Decide

```basic
Class App Inherits ConsoleApplication
  Handles Function Run(args() As String) As Integer
    Dim degrees As Double = 23.5

    If degrees > 30 Then
      Print "It is hot."
    ElseIf degrees > 18 Then
      Print "It is warm."
    Else
      Print "Take a jacket."
    End If

    ' both must be true
    Dim raining As Boolean = False
    If degrees > 18 And Not raining Then
      Print "Let us go outside."
    End If
    Return 0
  End Function
End Class
```

Between `If` and `Then` stands a question with the answer yes or no. Only the lines below the first
question that is answered with yes run; those after `Else` run when none was.

| Written | Means |
|---|---|
| `=`, `<>` | equal, not equal |
| `<`, `<=`, `>`, `>=` | smaller, smaller or equal, greater, greater or equal |
| `And`, `Or`, `Not` | both, at least one, the opposite |

It prints:

```text
It is warm.
Let us go outside.
```

*Try it:* change `degrees` until each of the three texts has appeared.

## Step 4: Repeat

```basic
Class App Inherits ConsoleApplication
  Handles Function Run(args() As String) As Integer
    ' count from 1 to 5
    For n As Integer = 1 To 5
      Print Str(n) + " times 7 is " + Str(n * 7)
    Next

    ' a list of texts
    Dim names() As String
    names.Append "Mia"
    names.Append "Ben"
    names.Append "Aylin"
    names.Sort
    For Each name As String In names
      Print "Hello " + name
    Next

    ' repeat as long as something is true
    Dim money As Double = 100
    Dim years As Integer = 0
    While money < 150
      money = money * 1.05
      years = years + 1
    Wend
    Print "After " + Str(years) + " years: " + Format(money, "0.00")
    Return 0
  End Function
End Class
```

- `For … Next` counts. The lines between run once for each number.
- `names()` with brackets is an **array**: a list. `Append` puts something at the end. The first entry
  is `names(0)`, not `names(1)`.
- `For Each … Next` takes one entry after the other.
- `While … Wend` repeats as long as the question is answered with yes.

It prints:

```text
1 times 7 is 7
2 times 7 is 14
3 times 7 is 21
4 times 7 is 28
5 times 7 is 35
Hello Aylin
Hello Ben
Hello Mia
After 9 years: 155.13
```

*Try it:* how many years does it take until the money has doubled?

## Step 5: Give things a name

When you need the same lines in several places, give them a name. Such a named piece is a **method**.
Choose **Insert → Module**, call it `Temperature`, and write two methods into it:

```basic
Module Temperature
  ' a Function gives a result back
  Function ToFahrenheit(celsius As Double) As Double
    Return celsius * 9 / 5 + 32
  End Function

  ' a Sub does something and gives nothing back
  Sub Show(celsius As Double)
    Dim line As String = Str(celsius) + " C = " + Str(ToFahrenheit(celsius)) + " F"
    If celsius < 0 Then line = line + " (ice!)"
    Print line
  End Sub
End Module
```

The program uses them:

```basic
Class App Inherits ConsoleApplication
  Handles Function Run(args() As String) As Integer
    Print Format(Temperature.ToFahrenheit(20), "0.0")
    Temperature.Show(-5)
    Temperature.Show(31)
    Return 0
  End Function
End Class
```

In the brackets stand the **parameters**: what the method needs to know. A `Function` gives a result
back with `Return`, a `Sub` only does something.

It prints:

```text
68.0
-5 C = 23 F (ice!)
31 C = 87.8 F
```

*Try it:* write a function `ToCelsius` for the other direction.

## Step 6: Describe your own things

A **class** describes a kind of thing: what it knows (**properties**) and what it can do (methods).
Choose **Insert → Class** and call it `Item`:

```basic
Class Item
  Property Name As String
  Property Count As Integer = 1
  Private Property mSingle As Double

  ' runs when an object is made with New
  Sub Constructor(name As String, singlePrice As Double)
    Self.Name = name
    mSingle = singlePrice
  End Sub

  Function Price() As Double
    Return Count * mSingle
  End Function

  Function Line() As String
    Return Str(Count) + " x " + Name + ": " + Format(Price, "0.00")
  End Function
End Class
```

From the class you make as many **objects** as you like, with `New`:

```basic
Class App Inherits ConsoleApplication
  Handles Function Run(args() As String) As Integer
    Dim list() As Item
    list.Append New Item("Bread", 2.80)
    list.Append New Item("Milk", 1.15)
    list(1).Count = 3

    Dim total As Double = 0
    For Each i As Item In list
      Print i.Line
      total = total + i.Price
    Next
    Print "Total: " + Format(total, "0.00")
    Return 0
  End Function
End Class
```

`list(1).Count = 3` changes only the milk: each object has its own values. `Private` hides `mSingle`
from the rest of the program, so nobody changes the price by mistake.

It prints:

```text
1 x Bread: 2.80
3 x Milk: 3.45
Total: 6.25
```

*Try it:* give the class a property `Shop As String` and print it in `Line`.

## Step 7: Keep something

What is in variables is gone when the program ends. A file stays:

```basic
Class App Inherits ConsoleApplication
  Handles Function Run(args() As String) As Integer
    Dim f As FolderItem = SpecialFolder.Temporary.Child("learn-notes.txt")

    Dim out As TextOutputStream = TextOutputStream.Create(f)
    out.WriteLine "Buy bread"
    out.WriteLine "Call Aylin"
    out.Close

    Dim inp As TextInputStream = TextInputStream.Open(f)
    While Not inp.EOF
      Print "- " + inp.ReadLine
    Wend
    inp.Close
    f.Delete

    ' something can go wrong: say what to do then
    Try
      inp = TextInputStream.Open(f)
      Print "never printed: the file is gone"
    Catch e As IOException
      Print "The file cannot be opened."
    End Try
    Return 0
  End Function
End Class
```

`FolderItem` is a place on the disk, `Child` a file or folder in it. `Create` writes a new file,
`Open` reads one. `EOF` means "end of file". Files can be missing or locked: when a line between `Try`
and `Catch` fails, the program continues at `Catch` instead of ending.

It prints:

```text
- Buy bread
- Call Aylin
The file cannot be opened.
```

*Try it:* write the names from step 4 into a file and read them back.

## Step 8: A window

Now a program with a window: a shopping list that is still there tomorrow. Choose **File → New
project → Desktop project** and call the window `MainWindow`. Drag a `TextField`, two `PushButton`s and a
`ListBox` into the window and give them the names from the layout below. A program with a window does
not run from top to bottom. It waits, and when something happens – a click, a chosen line – the method
for this **event** runs. Double-click a button to write its `Action`.

This is the whole window, the layout as the designer writes it and then the code:

```basic
Window MainWindow
  Layout As Window
    Size = 360, 320
    Title = "Shopping list"
    Visible = True
    Control EntryField As TextField
      Frame = 20, 20, 220, 22
      Text = ""
    End Control
    Control AddButton As PushButton
      Frame = 250, 20, 90, 22
      Caption = "Add"
      Default = True
    End Control
    Control ItemList As ListBox
      Frame = 20, 56, 320, 200
      ColumnCount = 1
    End Control
    Control DoneButton As PushButton
      Frame = 20, 272, 120, 22
      Caption = "Done"
      Enabled = False
    End Control
  End Layout

  ' the window opens: read the list of the last time
  Handles Sub Open()
    Dim f As FolderItem = ListFile
    If Not f.Exists Then Return
    Dim inp As TextInputStream = TextInputStream.Open(f)
    While Not inp.EOF
      ItemList.AddRow inp.ReadLine
    Wend
    inp.Close
  End Sub

  ' a click on Add
  Handles Sub AddButton.Action()
    Dim name As String = EntryField.Text.Trim
    If name = "" Then Return
    ItemList.AddRow name
    EntryField.Text = ""
    EntryField.SetFocus
    Save
  End Sub

  ' another line of the list was chosen
  Handles Sub ItemList.Change()
    DoneButton.Enabled = ItemList.ListIndex >= 0
  End Sub

  ' a click on Done: take the chosen line away
  Handles Sub DoneButton.Action()
    ItemList.RemoveRow ItemList.ListIndex
    Save
  End Sub

  Private Function ListFile() As FolderItem
    Return SpecialFolder.Documents.Child("shopping list.txt")
  End Function

  Private Sub Save()
    Dim out As TextOutputStream = TextOutputStream.Create(ListFile)
    For row As Integer = 0 To ItemList.ListCount - 1
      out.WriteLine ItemList.List(row)
    Next
    out.Close
  End Sub
End Window
```

*Try it:* clear the whole list with a third button (`ItemList.DeleteAllRows`), or show the number of
entries in the title: `Self.Title = Str(ItemList.ListCount) + " things to buy"`.

## How to go on

- [The language](language/README.md) and [the framework](framework/README.md): everything there is.
  In the IDE press **F1** on a word.
- Something goes wrong and you do not see why: click beside a line to set a breakpoint and press F5.
  The program stops there and shows the values of all variables ([Debugger](ide.md)).
- [Units of measure](language/units.md) let the compiler check your formulas.
- [Adds](adds/README.md) bring more: ZIP files, charts, QR codes, databases.
