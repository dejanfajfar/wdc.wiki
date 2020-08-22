# Start [command]

## Name

```wdc start``` - Starts a new work task

## Syntax

```bash
wdc start START_TIME [-t|--tag TAG...] [-m|--messages MESSAGE] [-e|--end END_TIME] [-d|--date DATE]
```

## Description

The bread and butter command of **wdc**. It starts a new task with the given parameters.

**NOTE:** Closing old tasks is not required because it is _assumed_ that the previous task is finished if a new one is started.

### Arguments

> START_TIME

The time at which the task was started.

### Options

> -t, --tag

A tag to be associated with the work task.

This is useful to associate the task with an external ID (ticketing system, time booking, bug ID,...)

**NOTE:** multiple tags can be provided by repeating the option multiple times

> -m, --message

A message to be associated with the task. Used for storing notes or short summaries of the work done.

> -e, --end

An optional time at which this task was finished

> -d, --date

The date on which this task was undertaken.

If no value is provided then _today_ is assumed

## Examples

Start a anonymous task at 8:30 in the morning

```bash
$ wdc start 0830
```

If you would like to **tag** the task with an external ticket ID

```bash
$ wdc start 0830 -t 8642
```

You can provide multiple tags

```bash
$ wdc start 0830 -t 8642 -t bug -t ui
```

Associating notes, with additional details, is also supported

```bash
$ wdc start 0830 -m 'Performance improvements on the customer selection screen'
```

