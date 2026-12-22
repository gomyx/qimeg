# qimeg

TOML diff tool: qimeg compares two configuration files by meaning, ignoring order and formatting.

## Text diffs mislead

Reordering tables, switching between inline and expanded syntax or rewrapping an array produces a large textual diff with no change in behaviour. The one value that did change hides inside it. Comparing parsed data removes the noise.

## Usage

```sh
qimeg old.toml new.toml
qimeg --ignore 'tool.cache.*' a.toml b.toml
qimeg --format json base.toml override.toml
```

Each difference is one line with a marker, the dotted key path and the old and new values.

## Change kinds

- `+` for a key present only in the second file.
- `-` for a key present only in the first.
- `~` for a changed value.
- `!` for a changed type, such as a string becoming an integer.

The last category deserves its own marker because `"8080"` and `8080` look alike to a person and not to a program.

## Arrays

Order usually matters in arrays, so they are compared by position. For lists of tables that have a natural identifier, `--key name` matches elements by that field, so that inserting an entry at the top does not report every later one as changed. `--unordered` treats named arrays as sets.

## Dates and floats

Offset datetimes are compared as instants, so the same moment written in two zones is equal. Floats are compared exactly, with a special case for not-a-number which equals itself here to avoid permanent phantom differences. Integers written in hexadecimal equal their decimal form.

## Comments

Comments are not part of the data and are ignored by default. `--comments` adds a section listing comment changes, which is useful when a file documents its own settings and someone removed the explanation.

## Git integration

Registering qimeg as an external diff driver for `*.toml` makes `git log -p` show semantic changes. `qimeg --install-driver` prints the two configuration snippets for you to add and changes nothing itself.

## Exit status

0 means equivalent, 1 means different and 2 means a file failed to parse, matching the convention of the classic diff utility. This makes it simple to assert that a formatting commit changed nothing.

## Three way comparison

Given a common base and two edited versions, `--merge-base` shows which side changed each key and highlights keys both sides changed differently. It does not write a merged file.

## Installing

It is pure Python and uses the standard TOML reader on recent interpreters, falling back to the small `tomli` package on older ones.

## Secrets in output

Keys containing words such as password or token have their values masked in the report, with a note that they changed. `--reveal` disables masking for local use.

## Lock files

Generated lock files are large and reordered freely by their tools. For the common layout of a `package` array, the name and version pair is used as the identifier automatically, so the report reads as a list of upgrades, additions and removals.

## Errors

A parse failure reports the file, line and column along with the parser's message. Duplicate keys are errors under the specification, and both locations are shown.

## Output order

Changes are listed by key path, so two runs on the same pair of files print identical reports.
