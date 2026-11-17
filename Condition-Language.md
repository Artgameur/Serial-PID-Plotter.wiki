# Condition Language

Custom stop conditions ([Recording Tests](Recording-Tests)) and the **Start when** condition of
[chains](Chains) are written in a small expression language. A condition is checked on each new
sample; a stop condition ends the test when it is true.

## Examples

| Condition | Ends the test when |
|---|---|
| `Temp >= 20` | the temperature reaches 20 |
| `t > 60` | 60 seconds have passed |
| `held(abs(Temp - 17) <= 0.1, 250)` | the temperature stays within 0.1 of 17 for 250 samples |
| `held(abs(watch - ref) <= band, N)` | the same as the **Settled** stop, with its settings |
| `abs(watch - start) >= 5` | the watched variable moved 5 units from where the test started |
| `abs(slope(watch, 50)) < 0.01 && n > 500` | it changes less than 0.01 per second (over the last 50 samples), after 500 samples |
| `"Out [%]" > 95 \|\| t > 300` | the output saturates, or after 5 minutes |
| `highest(Temp, 200) - lowest(Temp, 200) < 0.2` | the last 200 samples span less than 0.2 |

## Operators

| Kind | Operators |
|---|---|
| Arithmetic | `+ - * /`, unary `-` |
| Comparison | `< <= > >= == !=` |
| Logic | `&&` (and), `\|\|` (or), `!` (not) |
| Grouping | `( )` |

Usual precedence: `1 + 2 * 3 == 7` is true.

## Names

- **Variables** by name: `Temp`. With spaces or a unit, use the full name in quotes: `"Temp [°C]"`. The
  name alone works too when there is a unit: `"Temp"`.
- **Handles**, from the Compare tab's settings:

| Handle | Value |
|---|---|
| `ref` | the Constant variable (ex: the setpoint) |
| `watch` | the Watched variable (ex: the temperature) |
| `band` | the tolerance, in units (Within / 1 unit =) |
| `N` | the number of samples (Last samples) |
| `t` | seconds since the test started |
| `n` | samples since the test started (the first sample is 1) |
| `start` | the watched variable when the test started. In Start when: when the last test started. |

## Functions

| Function | Value |
|---|---|
| `abs(x)` | absolute value |
| `min(a, b)`, `max(a, b)` | the smaller / larger of two values |
| `held(cond, k)` | true when `cond` was true on each of the last k samples |
| `avg(x, k)` | average of x over the last k samples |
| `lowest(x, k)`, `highest(x, k)` | lowest / highest x over the last k samples |
| `prev(x, k)` | x, k samples ago |
| `slope(x, k)` | change of x per second, over the last k samples |

`k` goes up to 10 000. A function over samples cannot be inside another one (`avg(avg(Temp, 2), 2)`
is refused: it would be too slow).

## Missing values

- A variable with no value in the latest sample, a division by zero, or a function without enough
  samples yet (`avg(Temp, 100)` after 50 samples) gives **no value**.
- A comparison with no value is **false**, `!=` included. So `!(Temp > 0)` is true when Temp has no
  value.
- `held` is false until it has k samples.

## Errors

The note under the condition shows what is wrong and where: "Unknown name at character 12.",
"Syntax error at character 9.", "A function over samples cannot be inside another (character 5).",
"Condition too long." (64 names, numbers and operators at most, about 30 operations). Before any data is received, the names cannot be
checked yet: the note says "Checked when the variables are received."
