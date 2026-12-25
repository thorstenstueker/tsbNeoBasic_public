# Beispiele

Alle Beispiele sind vollständige Methoden. Sie wurden mit tsbNeoBasic 0.43.0 übersetzt
(`tsbneobasic check`). `db` ist eine verbundene `PostgreSQLDatabase`.

## Verbinden

```basic
Function Verbinden(passwort As String) As PostgreSQLDatabase
  Dim db As New PostgreSQLDatabase
  db.Host = "server.firma.lan"
  db.Port = 5432
  db.DatabaseName = "firma"
  db.UserName = "app"
  db.Password = passwort
  db.AppName = "Lagerverwaltung"
  db.Timeout = 10
  If Not db.Connect Then
    If db.SQLState = "28P01" Then
      System.DebugLog "Falsches Passwort"
    Else
      System.DebugLog "Keine Verbindung: " + db.ErrorMessage
    End If
    Return Nil
  End If
  System.DebugLog "Verbunden mit PostgreSQL " + db.ServerVersion
  Return db
End Function
```

Passwörter nicht als Text in den Code schreiben: Der Compiler warnt davor, weil sie mit `strings`
aus dem Programm lesbar sind. Aus einer Einstellung, einer Eingabe oder einer Umgebungsvariablen
holen.

## Abfragen

```basic
Sub KundenZeigen(db As PostgreSQLDatabase, ort As String)
  Dim rs As RowSet = db.SelectSQL("SELECT id, name, umsatz, seit FROM kunde WHERE ort = $1 ORDER BY name", ort)
  System.DebugLog Str(rs.RowCount) + " Kunden"
  While Not rs.AfterLastRow
    Dim id As Integer = rs.Column("id").IntegerValue
    Dim name As String = rs.Column("name").StringValue
    Dim umsatz As Currency = rs.Column("umsatz").CurrencyValue
    Dim seit As String = rs.Column("seit").StringValue
    System.DebugLog Str(id) + " " + name + " " + Str(umsatz) + " " + seit
    rs.MoveToNextRow
  Wend
End Sub
```

Ein einzelner Wert:

```basic
Function AnzahlKunden(db As PostgreSQLDatabase) As Integer
  Return db.SelectSQL("SELECT count(*) AS n FROM kunde").Column("n").IntegerValue
End Function
```

NULL erkennen:

```basic
Function TelefonOderLeer(rs As RowSet) As String
  If rs.Column("telefon").IsNull Then Return "(keine Nummer)"
  Return rs.Column("telefon").StringValue
End Function
```

## Ändern, neue Nummer zurückbekommen

```basic
Function KundeAnlegen(db As PostgreSQLDatabase, name As String, ort As String) As Integer
  Dim rs As RowSet = db.SelectSQL("INSERT INTO kunde (name, ort) VALUES ($1, $2) RETURNING id", name, ort)
  Return rs.Column("id").IntegerValue
End Function
```

Zahl der geänderten Zeilen:

```basic
Function Umbenennen(db As PostgreSQLDatabase, alt As String, neu As String) As Integer
  Dim args() As Variant
  args.Append(neu)
  args.Append(alt)
  Dim none() As Integer
  Dim r As TsbPgResult = db.Run("UPDATE kunde SET ort = $1 WHERE ort = $2", args, none, Nil, True)
  ' CommandTag ist z. B. "UPDATE 3"
  Dim parts() As String = Split(r.CommandTag, " ")
  Return Val(parts(parts.Ubound))
End Function
```

Oder mit `RETURNING` und `RowCount`:
`db.SelectSQL("UPDATE … RETURNING id", …).RowCount`.

## Mehrere Anweisungen auf einmal

Ohne Parameter darf `ExecuteSQL` mehrere Anweisungen enthalten:

```basic
Sub TabellenAnlegen(db As PostgreSQLDatabase)
  db.ExecuteSQL("CREATE TABLE IF NOT EXISTS kunde (id serial PRIMARY KEY, name text NOT NULL, ort text, umsatz numeric(12,2) DEFAULT 0, seit date DEFAULT current_date);" _
  + "CREATE INDEX IF NOT EXISTS kunde_ort ON kunde (ort)")
End Sub
```

## Transaktion

```basic
Sub Umbuchen(db As PostgreSQLDatabase, von As Integer, nach As Integer, betrag As Currency)
  db.BeginTransaction
  Try
    db.ExecuteSQL("UPDATE konto SET stand = stand - $1 WHERE id = $2", betrag, von)
    db.ExecuteSQL("UPDATE konto SET stand = stand + $1 WHERE id = $2", betrag, nach)
    db.CommitTransaction
  Catch e As DatabaseException
    If db.IsConnected Then db.RollbackTransaction
    Raise e
  End Try
End Sub
```

## Vorbereitete Anweisung

Lohnt sich, wenn dieselbe Anweisung oft läuft: Der Server plant sie nur einmal.

```basic
Sub VieleEinfuegen(db As PostgreSQLDatabase, namen() As String)
  Dim ps As SQLitePreparedStatement = db.Prepare("INSERT INTO kunde (name, ort) VALUES ($1, $2)")
  db.BeginTransaction
  For Each n As String In namen
    ps.ExecuteSQL(n, "Barntrup")
  Next
  db.CommitTransaction
End Sub
```

Mit gebundenen Werten:

```basic
Function KundeNach(db As PostgreSQLDatabase, id As Integer) As String
  Dim ps As SQLitePreparedStatement = db.Prepare("SELECT name FROM kunde WHERE id = $1")
  ps.Bind(0, id)
  Dim rs As RowSet = ps.SelectSQL
  If rs.AfterLastRow Then Return ""
  Return rs.Column("name").StringValue
End Function
```

## Binärdaten (bytea)

```basic
Sub BildSpeichern(db As PostgreSQLDatabase, id As Integer, f As FolderItem)
  Dim bs As BinaryStream = BinaryStream.Open(f, False)
  Dim data As MemoryBlock = bs.Read(bs.Length)
  bs.Close
  db.ExecuteSQL("UPDATE kunde SET bild = $1 WHERE id = $2", data, id)
End Sub

Function BildLaden(db As PostgreSQLDatabase, id As Integer) As MemoryBlock
  Dim rs As RowSet = db.SelectSQL("SELECT bild FROM kunde WHERE id = $1", id)
  If rs.AfterLastRow Or rs.Column("bild").IsNull Then Return Nil
  Dim s As String = rs.Column("bild").StringValue
  Dim mb As New MemoryBlock(s.LenB)
  If s.LenB > 0 Then mb.StringValue(0, s.LenB) = s
  Return mb
End Function
```

## Zeilen in Code bauen

```basic
Sub ArtikelNeu(db As PostgreSQLDatabase)
  Dim row As New DatabaseRow
  row.Column("nummer") = "A-1001"
  row.Column("bezeichnung") = "Schraube M4"
  row.Column("preis") = 0.12
  db.AddRow("artikel", row)
End Sub
```

## Gelesene Zeilen ändern und löschen

```basic
Sub PreiseErhoehen(db As PostgreSQLDatabase)
  Dim rs As RowSet = db.SelectSQL("SELECT nummer, preis FROM artikel WHERE preis < $1", 1)
  While Not rs.AfterLastRow
    rs.EditRow
    rs.Column("preis").DoubleValue = rs.Column("preis").DoubleValue * 1.05
    rs.SaveRow
    rs.MoveToNextRow
  Wend
End Sub

Sub ArtikelEntfernen(db As PostgreSQLDatabase, nummer As String)
  Dim rs As RowSet = db.SelectSQL("SELECT nummer FROM artikel WHERE nummer = $1", nummer)
  If Not rs.AfterLastRow Then rs.RemoveRow
End Sub
```

Für viele Zeilen ist ein einziges `UPDATE … WHERE …` deutlich schneller: `SaveRow` braucht eine
Anweisung je Zeile und sucht die Zeile über alle gelesenen Spalten.

## Schema lesen

```basic
Sub SchemaAusgeben(db As PostgreSQLDatabase)
  Dim tables As RecordSet = db.TableSchema
  If tables = Nil Then Return
  While Not tables.EOF
    Dim t As String = tables.Field("TableName").StringValue
    System.DebugLog "Tabelle " + t
    Dim cols As RecordSet = db.FieldSchema(t)
    While cols <> Nil And Not cols.EOF
      System.DebugLog "  " + cols.Field("ColumnName").StringValue + " Typ " + cols.Field("FieldType").StringValue + " Länge " + cols.Field("Length").StringValue
      cols.MoveNext
    Wend
    tables.MoveNext
  Wend
End Sub
```

## Benachrichtigungen (LISTEN/NOTIFY)

Eine Unterklasse behandelt das Ereignis:

```basic
Class LagerDatenbank Inherits PostgreSQLDatabase
  Handles Sub ReceivedNotification(name As String, id As Integer, extra As String)
    System.DebugLog "Kanal " + name + " von Prozess " + Str(id) + ": " + extra
  End Sub
End Class
```

Hören und regelmäßig nachsehen, z. B. mit einem Timer:

```basic
Class NotificationPoller Inherits Timer
  Property Db As LagerDatenbank

  Handles Sub Action()
    If Db <> Nil Then Db.CheckForNotifications
  End Sub
End Class

Sub Starten(db As LagerDatenbank) 
  db.Listen("lager")
  Dim t As New NotificationPoller
  t.Db = db
  t.Period = 500
  t.RunMode = Timer.RunModes.Multiple
End Sub
```

(Den Timer in einer Eigenschaft halten, damit er nicht freigegeben wird.)

Senden, aus demselben oder einem anderen Programm:

```basic
Sub BestandGeaendert(db As PostgreSQLDatabase, artikel As String)
  db.Notify("lager", artikel)
End Sub
```

Oder in SQL, z. B. in einem Trigger: `PERFORM pg_notify('lager', NEW.nummer);`. Benachrichtigungen
kommen erst beim `COMMIT` der sendenden Transaktion an.

## Large Objects

```basic
Function DateiAblegen(db As PostgreSQLDatabase, inhalt As String) As Integer
  db.BeginTransaction
  Dim oid As Integer = db.CreateLargeObject
  Dim lo As PostgreSQLLargeObject = db.OpenLargeObject(oid, PostgreSQLDatabase.InvWrite)
  lo.Write(inhalt)
  lo.Close
  db.CommitTransaction
  Return oid
End Function

Function DateiHolen(db As PostgreSQLDatabase, oid As Integer) As String
  db.BeginTransaction
  Dim lo As PostgreSQLLargeObject = db.OpenLargeObject(oid, PostgreSQLDatabase.InvRead)
  Dim teile() As String
  Do
    Dim stueck As String = lo.Read(65536)
    If stueck.LenB = 0 Then Exit Do
    teile.Append(stueck)
  Loop
  lo.Close
  db.CommitTransaction
  Return Join(teile, "")
End Function
```

Für Dateien bis einige MB ist eine `bytea`-Spalte einfacher. Large Objects lohnen sich, wenn man
Teile lesen oder schreiben will.

## Fehler auswerten und wiederholen

```basic
Sub BuchenMitWiederholung(db As PostgreSQLDatabase, sql As String)
  For versuch As Integer = 1 To 3
    Try
      db.BeginTransaction
      db.ExecuteSQL("SET TRANSACTION ISOLATION LEVEL SERIALIZABLE")
      db.ExecuteSQL(sql)
      db.CommitTransaction
      Return
    Catch e As DatabaseException
      If db.IsConnected Then db.RollbackTransaction
      If db.SQLState <> "40001" And db.SQLState <> "40P01" Then Raise e
    End Try
  Next
  Raise New DatabaseException("nach 3 Versuchen nicht gebucht", 1)
End Sub
```

## Lange Abfrage in einem Thread (Desktop)

Jeder Thread braucht seine eigene Verbindung.

```basic
Class BerichtThread Inherits Thread
  Property Passwort As String
  Property Ergebnis As Integer

  Handles Sub Run()
    Dim db As New PostgreSQLDatabase
    db.Host = "server.firma.lan"
    db.DatabaseName = "firma"
    db.UserName = "bericht"
    db.Password = Passwort
    If Not db.Connect Then Return
    Ergebnis = db.SelectSQL("SELECT count(*) AS n FROM buchung WHERE jahr = $1", 2026).Column("n").IntegerValue
    db.Close
  End Sub
End Class
```

## Rohdaten der Verbindung

```basic
Sub VerbindungZeigen(db As PostgreSQLDatabase)
  Dim c As TsbPgConnection = db.Connection
  System.DebugLog "Prozess " + Str(c.ProcessID)
  System.DebugLog "Zeitzone " + c.ServerParameters.Lookup("TimeZone", "").StringValue
  System.DebugLog "Kodierung der Datenbank " + c.ServerParameters.Lookup("server_encoding", "").StringValue
  db.ExecuteSQL("DO $$ BEGIN RAISE NOTICE 'Hallo'; END $$")
  System.DebugLog "Letzte Meldung: " + c.LastNotice
End Sub
```
