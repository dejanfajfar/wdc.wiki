# Export [command]

## Name

```wdc export``` - Export the given month to a file or the _stdout_

## Syntax

```bash
wdc export [-d|--date DATE] [-o|--output FILE_NAME] [--csv] [--pipe] [-r|--raw]
```

## Description

### Options

> -d, --date

The date for which the export will be done. 

If no date is provided then _Today_ is assumed.

**NOTE:** Only the year and month part of the date are used, the day is ignored

> -o, -output

The file location where the export should be written to.

If no file path is provided then ```export_{date}.CSV|JSON``` is used.

**NOTE:** The file extension is determined by the export format.

### Flags

> --csv

The export will be done in a CSV format using a semicolon _;_ separator

If this flag is not provided then a **JSON** export type is assumed

> --pipe

The content of the export file is also written to the ```stdout``` stream.

> -r, --raw

By default only the latest/current version of each task is exported. If you require all versions of all tasks then this flag will do that.

## Examples

Simple export of the current month into the default export file

```bash
$ wdc export
```

Export the current month in a **csv** format

```bash
$ wdc export --csv
```

Export a given month in **csv** format

```bash
$ wdc export -d 2020-10-25 --csv
```

This will export the latest version of all tasks that have been booked in October 2020

