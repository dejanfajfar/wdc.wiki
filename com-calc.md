# Calc [command]

## Name

```wdc calc``` - Calculate the end time of the current working day

## Syntax

```bash
wdc calc START_TIME [-b|--break_duration BREAK_DURATION] [-d|--workday_duration WORKDAY_DURATION]
```

## Description

### Arguments

> START_TIME

The non optional start time of the working day. This has to be provided and no default value is assumed. 


### Options

> -b, --break_duration

The duration of the lunch break in minutes. 

If no value is provided then **30** minutes are assumed

> -d, --workday_duration

The duration of the workday.

If no value is provided then **7 hours** and **45 minutes** (```0745```) are assumed


## Examples

Basic usage example

```bash
$ wdc calc 0800
1615
```

Providing a custom break duration

```bash
$ wdc 0800 -b 45
1630
```

This can also be used to skip the lunch break

```bash
$ wdc 0800 -b 0
1545
```

Provide a custom work day duration. A workday of exactly 8 hours

```bash
$ wdc 0800 -d 0800
1630
```
