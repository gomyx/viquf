# viquf

Barcode check digit validator: viquf verifies product and book identifiers in a list and pinpoints likely typing errors.

## Bad codes are expensive

A single mistyped digit in a product catalogue means a scan that fails at the till or an order for the wrong item. The last digit exists to catch this, yet spreadsheets import these numbers without looking.

## Usage

```sh
viquf 4006381333931
viquf --column sku catalogue.csv
viquf --complete 978030640615
```

The `--complete` form computes the missing final digit.

## Supported schemes

| Scheme | Length | Weights |
|---|---|---|
| EAN-13 | 13 | alternating 1 and 3 |
| UPC-A | 12 | alternating 3 and 1 |
| EAN-8 | 8 | alternating 3 and 1 |
| ISBN-10 | 10 | 10 down to 1, modulo 11 |
| GTIN-14 | 14 | alternating 3 and 1 |

## Error hints

When a check fails, viquf tries single digit substitutions and adjacent swaps and lists the candidates that would pass. There are always several, so none is applied automatically. If a second file of known codes is supplied with `--catalogue`, candidates present in it are listed first, which usually identifies the intended one.

## Spreadsheet damage

Spreadsheets drop leading zeros and turn long numbers into scientific notation. Both are detected. A twelve digit value that validates after restoring a zero is reported as such, while a value in exponent form is unrecoverable and labelled that way.

## What passing means

A valid checksum says the number is well formed, not that it is assigned to any product. Some transpositions also pass, specifically swaps of neighbouring digits that differ by five. The documentation says this so that nobody treats the check as proof.

## Prefixes

The leading digits indicate the numbering organisation and not the country of manufacture. The tool reports the organisation and flags prefixes reserved for in-store use, which should not appear in a supplier feed.

## Output and status

Results are written as CSV with the original row number, value, scheme and verdict. The exit status is 0 if all codes pass, 1 if any fail and 2 if the column is missing.

## Converting

`--to-isbn13` converts old book numbers by adding the 978 prefix and recomputing the digit, and the reverse works only for that prefix.

## Installing

A single script, no dependencies, no network.

## Batch hints

For a large file, the summary shows which kinds of error are most common. Many failures of one kind usually point at a single import step and not at individual typing, for instance every code from one supplier missing its first digit.

## Barcode images

The tool reads text only. Scan labels with a reader or a phone and pass the resulting strings in.

## Whitespace and hyphens

Spaces and hyphens commonly found in printed book numbers are removed before checking, and the original form is preserved in the output. Other characters cause the value to be rejected with its position. A final X is accepted only for ten character book numbers, where it stands for the value ten.

## Duplicates

Repeated codes within a column are reported even when valid, because two products sharing one barcode cause trouble at the register.

## Speed

A catalogue of a million rows is checked in a few seconds with constant memory apart from the duplicate set.
