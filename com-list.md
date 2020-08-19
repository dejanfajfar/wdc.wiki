# List [command]

## Name

```wdc list``` - Outputs a list of all tasks for a given date

## Syntax

```bash
wdc list [-d|--date DATE] [-a|--all]
```

## Description

### Options

> -d, --date

The date for which the task should be listed

### Flags

> -a, --all

Determines if all revisions of the tasks should be listed

**NOTE:** By default only the latest versions of the tasks are listed

## Examples

List tasks for _today_

```bash
$ wdc list
```

List **all** tasks for _today_

```bash
$ wdc list -a
```

List tasks for 25th of October 2020

```bash
$ wdc list -d 2020-10-25
```