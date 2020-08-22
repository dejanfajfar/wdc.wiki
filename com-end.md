# End [command]

## Name

```wdc end``` - Adds a end time to the last task of the day

## Syntax

```bash
wdc end [-e|--end END_TIME] [-d|--date DATE]
```

## Description

Automatically determines the last task of the day and applies an end time to it.

### Options

> -e, --end

An optional end time to be used as the tasks.

**NOTE:** By default the current time is taken

> -d, --date

If not _today_ should be taken but an arbitrary other date then this can be provided using this option.

**NOTE:** Dates with no tasks logged will be ignored

## Examples

Apply the current end time to the last task of the day

```bash
$ wdc end
```

If the final task should be completed at 16:30 (4:30PM)

```bash
$ wdc end -e 1630
```

Setting the end time to 16:30 on the 25th October 2020

```bash
$ wdc end -e 1630 -d 2020-10-25
```