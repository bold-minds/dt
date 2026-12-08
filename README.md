# dt

Datetime parsing and formatting for real-world inputs: it detects the format, accepts `any`, and returns a string.

[![tests](https://github.com/bold-minds/dt/actions/workflows/test.yaml/badge.svg?branch=main)](https://github.com/bold-minds/dt/actions/workflows/test.yaml)
[![coverage](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/clairevnext/b167e70d09b630dcf54254ba2628f76e/raw/coverage.json)](https://github.com/bold-minds/dt/actions/workflows/test.yaml)
[![Go Reference](https://pkg.go.dev/badge/github.com/bold-minds/dt.svg)](https://pkg.go.dev/github.com/bold-minds/dt)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## Why

Go's `time.Parse` needs the layout before it can parse. Ingested data (user input, API payloads, log lines, config values) arrives in whatever format the sender chose. `dt` tries a fixed list of common layouts, also accepts `time.Time` and Unix timestamps, and returns an empty string, a zero `time.Time` or an error instead of panicking. It uses only the standard library.

## Install

```bash
go get github.com/bold-minds/dt
```

Requires Go 1.21 or later. CI tests Go 1.21 (the `go` line in `go.mod`) and the latest stable Go.

## Quick start

```go
package main

import (
	"fmt"
	"time"

	"github.com/bold-minds/dt"
)

func main() {
	// RFC 3339 in, RFC 3339 out (the default)
	fmt.Println(dt.New("2026-01-15T10:30:00Z"))

	// Month name in, RFC 3339 out
	fmt.Println(dt.New("Jan 15, 2026"))

	// Unix seconds in
	fmt.Println(dt.New(int64(1768473000)))

	// Unix milliseconds out
	fmt.Println(dt.New("2026-01-15T10:30:00Z", dt.FormatAs(dt.Unix())))

	// Custom pattern out
	fmt.Println(dt.New("2026-01-15T10:30:00Z", dt.FormatAs(dt.Custom("YYYY-MM-DD"))))

	// Convert to another time zone
	la, _ := time.LoadLocation("America/Los_Angeles")
	fmt.Println(dt.New("2026-01-15T18:30:00Z", dt.ToTimezone(la)))

	// Drop the time of day
	fmt.Println(dt.New("2026-01-15T10:30:00Z", dt.DateOnly()))

	// Ordinal day
	fmt.Println(dt.New("2026-01-15T00:00:00Z", dt.FormatAs(dt.Custom("MMM DDD, YYYY"))))

	// Parse to time.Time (zero on failure)
	t := dt.Parse("01/15/2026")
	fmt.Println(t.Format(time.RFC1123))

	// Parse with an error that says why it failed
	if _, err := dt.ParseAny("not a date"); err != nil {
		fmt.Println(err)
	}
}
```

Output:

```
2026-01-15T10:30:00Z
2026-01-15T00:00:00Z
2026-01-15T10:30:00Z
1768473000000
2026-01-15
2026-01-15T10:30:00-08:00
2026-01-15
Jan 15th, 2026
Thu, 15 Jan 2026 00:00:00 UTC
dt: cannot parse "not a date" as datetime
```

## API

### Parse and format

| Function | What it does |
|---|---|
| `New(value any, opts ...Option) string` | Parses `value` and formats it. Returns `""` if `value` cannot be parsed, its type is not supported, or `DateOnly` and `TimeOnly` are both given. |
| `Parse(value any) time.Time` | Parses `value`. Returns the zero `time.Time` on any failure. |
| `ParseAny(value any) (time.Time, error)` | Parses `value`. The error says what went wrong: `nil` input, an unparseable string, an unsupported type, a number outside the timestamp range, or a zero `time.Time`. |

Accepted values: `time.Time`; every `int` and `uint` width and `float32`/`float64` as Unix timestamps (below 10,000,000,000 they are seconds, from there up to 9,999,999,999,999 milliseconds; floats keep fractional seconds; numeric input comes back in UTC); and strings in the layouts listed under [Supported input layouts](#supported-input-layouts).

### Output formats

`Format` is an interface with unexported methods; build one with these constructors and pass it to `FormatAs`.

| Constructor | Produces |
|---|---|
| `ISO() Format` | RFC 3339 (`2006-01-02T15:04:05Z07:00`), keeping the time's own offset. The default output. |
| `Unix() Format` | Unix milliseconds as a decimal string. |
| `Custom(pattern string) Format` | The pattern with the tokens below replaced; every other character is copied as is. |

`Custom` tokens, shown for 2026-03-05 14:07:09.123:

| Token | Output | Token | Output |
|---|---|---|---|
| `YYYY` | `2026` | `YY` | `26` |
| `MMMM` | `March` | `MMM` | `Mar` |
| `MM` | `03` | `M` | `3` |
| `DDD` | `5th` | `DD` | `05` |
| `D` | `5` | `HH` | `14` |
| `H` | `14` (Go has no unpadded 24-hour form) | `hh` | `02` |
| `h` | `2` | `mm` | `07` |
| `m` | `7` | `ss` | `09` |
| `s` | `9` | `.SSS` | `.123` |
| `SSS` | `123` | | |

Letter tokens match only when no other letter touches them, so `"Month: MM"` gives `Month: 03`.

### Options

`Option` is an interface with unexported methods; build one with these constructors.

| Option | Effect |
|---|---|
| `DateOnly() Option` | Zeroes the time of day, in the input's own zone; default output becomes `2006-01-02`. |
| `TimeOnly() Option` | Zeroes the date; default output becomes `15:04:05`. |
| `ToTimezone(tz *time.Location) Option` | Converts to `tz` before formatting. `nil` does nothing. |
| `FormatAs(format Format) Option` | Sets the output format. |

### Deprecated (v0.1.0)

The v0.1.0 names still work, in `legacy.go`, for source compatibility. New code should use the names above.

| v0.1.0 name | Use instead |
|---|---|
| `NewDatetime(value any, opts ...Option) string` | `New` |
| `ToDatetime(value string) time.Time` | `Parse` |
| `ParseDatetime(value any, expectedFormat string, customPattern string) (*ParseResult, error)` | `ParseAny` |
| `ParseTimeString(s string) (time.Time, error)` | `ParseAny` |
| `FormatDatetime(unixMillis int64, format string, customPattern string) (string, error)` | `New` with `FormatAs` |
| `DetectDatetimeFormat(input string) string` | nothing; the label has no use in the current API |
| `IsValidDatetimeFormat(format string) bool` | nothing |
| `type DatetimeFormat = Format` | `Format` |
| `type DatetimeOption = Option` | `Option` |
| `type DatetimeParseResult = ParseResult` | `ParseResult` |

Used only by those functions:

- `type ParseResult struct { UnixMillis int64; Format string; Pattern string }`, the result of `ParseDatetime`.
- The format labels `FormatUnix` (`"unix"`), `FormatISO` (`"iso"`), `FormatISOTZ` (`"iso-tz"`), `FormatDate` (`"date"`) and `FormatCustom` (`"custom"`).

## Supported input layouts

Strings are trimmed, ordinal suffixes (`1st`, `2nd`, `3rd`, `4th`, ...) are removed, and then these layouts are tried in order; the first match wins:

- **RFC 3339:** `2006-01-02T15:04:05Z07:00`, with or without fractional seconds
- **Date only:** `2006-01-02`
- **Time only:** `15:04:05`
- **Numeric dates:** `01/02/2006`, `1/2/2006`, `02/01/2006`, `2/1/2006`, `02.01.2006`, `2.1.2006`, `01-02-2006`, `1-2-2006`
- **Date and time:** `01/02/2006 15:04:05`, `02.01.2006 15:04:05`, `2006-01-02 15:04:05`
- **Month names:** `Jan 2 2006`, `Jan 2, 2006`, `January 2 2006`, `January 2, 2006`, `2 Jan 2006`, `2 January 2006`
- **Two-digit years:** `Jan 2 06`, `Jan 2, 06`, `1/2/06`, `01/02/06`, `2/1/06`, `02/01/06`

A string of up to 13 digits is read as a Unix timestamp, with the same seconds/milliseconds rule as numbers. Strings longer than 64 characters, and non-numeric strings shorter than 6, are rejected without trying any layout.

## Non-goals and limitations

- **English month names only.**
- **No relative times** such as "yesterday" or "2 hours ago".
- **No calendar arithmetic.** Use the `time` package.
- **No ambiguity resolution.** Month-first comes before day-first in the list, so `03/04/2023` is March 4th. If your input is day-first, parse it with `time.Parse` and an explicit layout.
- **`HH:MM` without seconds is not accepted.** Add `:00` or use `time.Parse`.
- **No bundled time zone data.** `ToTimezone` takes a `*time.Location` you load with `time.LoadLocation`.

## Related bold-minds packages

- [`bold-minds/to`](https://github.com/bold-minds/to): safe type conversion.
- [`bold-minds/txt`](https://github.com/bold-minds/txt): string formatting and manipulation.
- [`bold-minds/dig`](https://github.com/bold-minds/dig): nested data navigation, for pulling a timestamp out of decoded JSON.

## License

MIT, see [LICENSE](LICENSE).
