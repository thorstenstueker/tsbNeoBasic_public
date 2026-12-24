# Units of measure

A `Double` can carry a **unit of measure**. The compiler then checks every calculation with it:
milligrams cannot be added to millilitres, a dose in mg cannot be passed where mg/kg is
expected, and a number without a unit does not silently become a dose. Where two units measure
the same thing (mg and g, mg/ml and g/l, mmHg and kPa), the compiler converts between them.

Units exist only for the compiler: at run time a quantity is an ordinary `Double` holding the
number of its unit. There is no cost in speed or memory.

```basic
Dim dose As Double In mg = 250
Dim extra As Double In g = 0.5
Dim total As Double In mg = dose + extra      ' 750 (0.5 g is converted to 500 mg)
Dim volume As Double In ml = 5
Dim conc As Double In mg/ml = total / volume  ' 150
Print Str(conc In g/l)                         ' 150

Dim wrong As Double In mg = dose + volume      ' error: cannot add mg (mass) and ml (volume)
```

## Where a unit can be written

After `As Double` in

* `Dim`/`Var` and `Static` declarations, properties and module properties,
* parameters and return types of methods: `Function PerKg(dose As Double In mg, body As Double In kg) As Double In mg/kg`,
* constants: `Const kMaxDaily As Double In g = 4`,
* arrays: `Dim sides() As Double In cm`,
* `For Each`: `For Each d As Double In mg In doses` (the first `In` gives the unit, the
  second one the list; `For Each d As Double In doses` has no unit, as before).

Only `Double` takes a unit.

## Writing units

A unit is a name or a product and quotient of names, with whole exponents:
`mg`, `mg/ml`, `m/s^2`, `kg*m/s^2`, `1/min`, `(mg/kg)/d`, `cm^2`.

**Unit names are case-sensitive** (`mg` is milligram, `Mg` is unknown; `K` is kelvin), unlike
the rest of the language. The known units:

| Dimension | Units |
|---|---|
| length | `m`, `km`, `cm`, `mm`, `µm`/`um`, `nm` |
| mass | `kg`, `g`, `mg`, `µg`/`ug`/`mcg`, `ng`, `t` |
| time | `s`, `ms`, `µs`/`us`, `min`, `h`, `d` |
| volume | `l`/`L`, `dl`/`dL`, `cl`/`cL`, `ml`/`mL`, `µl`/`ul`/`µL`/`uL` |
| amount of substance | `mol`, `mmol`, `µmol`/`umol`, `nmol` |
| international units | `IU` (a dimension of its own: IU never convert to mass) |
| electric current | `A`, `mA`, `µA`/`uA` |
| temperature | `K` (kelvin only: °C and °F are not proportional to it and are not units here) |
| luminous intensity | `cd` |
| frequency | `Hz`, `kHz`, `MHz` |
| force | `N` |
| pressure | `Pa`, `hPa`, `kPa`, `bar`, `mbar`, `mmHg`, `cmH2O` |
| energy | `J`, `kJ`, `cal`, `kcal`, `Wh`, `kWh` |
| power | `W`, `mW`, `kW` |
| voltage | `V`, `mV` |

## Rules

* **`+`, `-` and comparisons** need the same dimension. The right side is converted to the
  unit of the left side; the result has the left side's unit.
* **`*` and `/`** combine units: mg / ml is mg/ml, mg/h × h is mg. A quantity times or divided
  by a plain number keeps its unit (`dose * 2`).
* **`^`** with a whole literal exponent: `side ^ 2` is in cm^2.
* **Literal numbers** take the unit of the other side: `dose > 100` compares with 100 mg,
  `Dim dose As Double In mg = 250` is 250 mg.
* **Assigning, passing arguments and returning** convert between units of one dimension
  (a `Double In g` passed to a parameter `In mg` arrives multiplied by 1000) and reject other
  dimensions.
* **A plain number that is not a literal** (a variable, a function result, a value read from a
  field) does not become a quantity by itself: write which unit it is in, `entered In kg`.
* **A quantity does not become a plain number by itself** either: write in which unit you want
  the number, `Str(dose In mg)`, `Format(p In kPa, "0.00")`, `Dim n As Double = dose In g`.
* A **ratio** of one dimension (mg/g, ml/l) is a plain number where one is expected:
  `Str(dose / extra)` is 0.5 for 250 mg and 0.5 g.

## `In`: giving and reading the unit

`expr In unit` does two things:

* for a **plain number**, it says which unit the number is in and makes it a quantity:
  `Dim weight As Double In kg = CDbl(field.Text) In kg`;
* for a **quantity**, it gives its number in that unit (a plain `Double`):
  `total In g` is 0.75 for 750 mg. A unit of another dimension is an error.

`In` binds more loosely than `+` and `-` and more tightly than comparisons:
`a + b In g > 5` is `((a + b) In g) > 5`.

## Messages

```text
error: cannot add mg (mass) and ml (volume)
error: unit mismatch: expected mg/kg (mass), found mg (mass)
error: this number has no unit, mg is expected: say which unit it is in, e.g. `… In mg`
error: this value is in mg: to use it as a plain number, say in which unit, e.g. `… In mg`
error: unknown unit `Mg` (known: …; names are case-sensitive)
```

## Notes

* Scripts run with the script interpreter do not support units (`In mg` is a syntax error
  there).
* Units are not kept in a `Variant`: `Dim v As Variant = dose In mg` stores the number.
* The conversions are done with `Double` arithmetic; a conversion factor such as 1000 or
  1/60 is applied once per conversion, so values may differ from exact decimal arithmetic in the
  last digits, as with any `Double`.
