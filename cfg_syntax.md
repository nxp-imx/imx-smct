# SMCT CFG syntax reference

This document describes the CFG syntax that SMCT accepts. It covers the commands, the attributes of each command, the resource usage lines and the syntax of the file itself. For each item, it indicates whether the legacy Perl `configtool.pl` from imx-sm also supports it.

## Table of contents
- [Overview](#overview)
- [File syntax](#file-syntax)
- [Command summary](#command-summary)
- [Project and board commands](#project-and-board-commands)
- [Functional safety commands (SMCT only)](#functional-safety-commands-smct-only)
- [Partitioning commands](#partitioning-commands)
- [Communication commands](#communication-commands)
- [Resource usage lines](#resource-usage-lines)
- [Resource definition lines](#resource-definition-lines)
- [Device CFG commands](#device-cfg-commands)
- [SMCT and Perl differences](#smct-and-perl-differences)
- [Parser details](#parser-details)
- [Complete example](#complete-example)

---

## Overview

A CFG file describes one System Manager configuration. It defines the build, the board, the domains (DOM), the logical machines (LM), the SCMI agents with their mailboxes and channels, and the resources assigned to each owner. There are two types of CFG files:

| File | Location | Content |
|---|---|---|
| Board CFG | `<SM FW root>/configs/<board>.cfg` | One board configuration |
| Device CFG | `<SM FW root>/devices/<soc>/configtool/device.cfg` and the `*mix.cfg` files it includes | Description of the SoC: TRDC, BCTRL, MIXes, resource definitions |

Every board CFG in imx-sm includes the device CFG of its SoC (`include ../devices/MIMX95/configtool/device.cfg`).

For a minimal board CFG that SMCT accepts without warnings, see the [Complete example](#complete-example).

### Terms

| Term | Meaning |
|---|---|
| Atom | One word in a line after macro expansion: a command keyword, a resource name, or an attribute. Commas and whitespace separate atoms; a quoted string remains within a single atom (`name="AP-S"`). |
| Owner | The domain, LM or SCMI agent that the current section creates. Resource usage lines assign resources to the current owner. |
| Atomic resource | One indivisible resource: an API resource, or an MBC, MRC, MDAC or BCTRL resource that SMCT creates from a token in a resource definition line. |
| API resource | An atomic resource that the SM FW exposes through SCMI (`CLK_*`, `PD_*`, `CPU_*`, ...). SMCT creates API resources from the SM FW headers that `MAKE` loads. |
| Macro resource | A named group of atomic resources defined by a resource definition line (`LPUART3: PD_WAKEUP, CLK_LPUART3, ...`). |
| Attribute template | A macro that contains only attributes (`OWNER: perm=rw, api=all`). |

### Configuration structure

Every command has one of the following roles:

| Role | Meaning | Commands |
|---|---|---|
| Section | Creates an owner (domain, LM or SCMI agent). The lines that follow belong to it until the next section starts or a `BOARD` line ends it. An `SCMI_AGENT<n>` section is nested in its LM: it ends at the next agent, LM, DOM or `BOARD`. | `DOM<n>`, `LM<n>`, `SCMI_AGENT<n>` |
| Element | Creates an object inside the current section | `MODE`, `MAILBOX`, `CHANNEL` |
| Setting | Sets a value or object of the whole configuration; it does not belong to a section | `MAKE`, `DOX`, `BOARD`, `FUSA_DEF`, `FUSA_TASK`, `TRDC_CONFIG_<x>`, `BCTRL_CONFIG_<x>`, `MIX`, `DEBUG` |
| Definition | Defines a name that later lines use | `NAME:` (macro), resource definition lines |
| Assignment | Assigns resources to the current section | Resource usage lines, automatic resources |
| Inclusion | Reads another CFG file at this point | `include` |

This tree shows how the commands build a configuration and which section each line belongs to:

```
Board CFG
├── include                       Inclusion   reads another CFG file, for example the device CFG
├── NAME:                         Definition  macro used by later lines
├── MAKE, DOX                     Setting     device, board, build tool, documentation
├── BOARD                         Setting     board define; also ends the current section
├── FUSA_DEF, FUSA_TASK           Setting     functional-safety values and periodic tasks
├── DOM<n>                        Section     domain
│   └── resource usage lines      Assignment  resources of the domain
└── LM<n>                         Section     logical machine
    ├── MODE                      Element     additional boot mode (mSel) of the LM
    ├── resource usage lines      Assignment  resources of the LM, start=/stop= steps
    └── SCMI_AGENT<n>             Section     SCMI agent of the LM
        ├── MAILBOX               Element     mailbox of the agent
        │   └── CHANNEL           Element     SMT/SCMI channel pair on the mailbox
        └── resource usage lines  Assignment  SCMI resources of the agent, including the
                                              automatic resources LMM_<n>, BASE_AGENT_<n>, SYS, FUSA
Device CFG
├── include                       Inclusion   reads the *mix.cfg files
├── NAME:                         Definition  macro used by later lines
├── resource definition lines     Definition  macro resources with MBC, MRC, MDAC, BCTRL tokens
├── TRDC_CONFIG_<x>               Setting     parameters of a TRDC instance
├── BCTRL_CONFIG_<x>              Setting     block-control instance
├── MIX                           Setting     MIX of the device
├── DOM<n>                        Section     domain
│   └── resource usage lines      Assignment  resources of the domain
└── DEBUG                         Setting     marks an existing domain as the debug domain
```

The tree shows where a line belongs, not a required order of lines.

### Perl support marker

Every command and attribute has a **Perl** column:

| Marker | Meaning |
|---|---|
| Yes | `configtool.pl` supports it with the same meaning |
| **No**: ... | SMCT only. `configtool.pl` ignores it or fails on it; the note says which |
| **Differs**: ... | Both tools support it, but the behavior differs; the note explains how |

Behavior marked **Known limitation** is the current SMCT behavior, but it is not intended and may change in a later release. Do not rely on it. [Known limitations](#known-limitations) lists all of them.

Tables with a **Required** column use the same format everywhere: `Yes` or `No`, followed by a semicolon and a description of what happens when the attribute is missing. For an optional attribute, that is its default.

Many tables say that an invalid value "stops the parsing of the current file". These checks are specific to SMCT: `configtool.pl` usually ignores such a value or stops with its own error. [Behavior differences](#behavior-differences) lists the cases with a known Perl behavior. SMCT still validates and generates what it parsed, and it can return exit code 0 in that case, so check the log (see [Error handling](#error-handling)).

CLI options such as `-c`, `-l` and `--store_log` are described in [SMCT command line options](readme.md#smct-command-line-options).

Features that only `configtool.pl` supports are listed in [Perl-only features](#perl-only-features-not-supported-by-smct).

---

## File syntax

### Lines, comments and continuation

```
# Full-line comment
BOARD               DEBUG_UART_INSTANCE=2    # inline comment
CHANNEL             db=0, xport=smt, check=crc32, rpc=scmi, type=a2p, \
                    test=default
```

| Rule | Perl |
|---|---|
| Blank lines are ignored. Leading and trailing whitespace is ignored. | Yes |
| `#` starts a comment, both at the start of a line and inline. A `#` inside a quoted string also starts a comment, so do not use `#` in quoted values. | **Differs**: both tools cut the line at the `#`, but SMCT keeps the text before it (`desc="A # B"` gives `A`), while Perl drops the whole quoted value |
| A line ending in `\` continues on the next line; the `\` is replaced by a space. | Yes |
| SMCT joins the lines before it removes comments, so a comment line that ends in `\` also comments out the next line. | **Differs**: Perl removes the comment of each line first, so a comment that ends in `\` does not affect the next line |
| Commas and whitespace are separators: `a=1, b=2` and `a=1 b=2` are the same. | Yes |
| Command keywords are uppercase and case-sensitive. Attribute keys are lowercase. | Yes |

### include

**Role:** Inclusion. Reads another CFG file at the point of the `include` line. The included lines continue the current section. If a new section starts in the included file, that section remains current after the included file is processed.

```
include ../devices/MIMX95/configtool/device.cfg
```

| Rule | Perl |
|---|---|
| `include <path>` parses another CFG file at this point. The path is relative to the directory of the file that contains the `include`. | Yes |
| Includes can be nested; each level resolves relative to its own file. | Yes |
| `include` must be lowercase. | Yes |
| An include does not reset the current owner (LM, DOM or agent). | Yes |

### Macros

**Role:** Definition. A line of the form `NAME: value` defines a macro. In subsequent lines, `NAME` is replaced with `value`. Macros have two typical uses.

**Macro resource: a group of resources.** The macro lists atomic resources, and its name then represents all of them. The device CFG defines one macro resource per peripheral or memory (`devices/MIMX95/configtool/wakeupmix.cfg`):

```
LPUART3:            PD_WAKEUP, CLK_LPUART3, MBC_W0=0.87, \
                    DAISY_LPUART3_CTS, DAISY_LPUART3_RXD, DAISY_LPUART3_TXD, \
                    PERLPI_LPUART3
```

`LPUART3` groups the power domain, the clock, the MBC block (created from the token `MBC_W0=0.87`) and the `DAISY_*` and `PERLPI_*` resources of the UART. The board CFG assigns all of them with one resource usage line (`configs/mx95evk.cfg`, M7 agent):

```
LPUART3             OWNER, test
```

See [Resource definition lines](#resource-definition-lines) for the tokens a macro resource can contain.

**Attribute template: predefined attribute values.** The macro lists only attributes, no resource. A resource usage line that names the template gets these attributes, so `OWNER` below is the same as writing `perm=rw, api=all`. Excerpts from `configs/mx95evk.cfg`:

```
# Common templates, defined once at the start of the board CFG
NOTIFY:             api=notify
ALL:                api=all
READONLY:           perm=ro

# Section template, redefined at the start of each DOM or LM section
LM1                 name="M7", rpc=scmi, boot=2, skip=1, did=4, safe=seenv
OWNER:              perm=rw, api=all

# Usage
M7P                 OWNER
FSB                 READONLY
BUTTON              NOTIFY
LPUART3             OWNER, test
```

- A template can be combined with more attributes on the same line, as in `OWNER, test`.
- Redefining a template per section allows the same name to provide the appropriate access for each owner: in `configs/mx95evk.cfg`, `OWNER` is `perm=sec_rw, api=all` in `LM0` and `perm=rw, api=all` in `LM1`.
- Do not repeat an attribute of the template on the same line with a different value (see [Attributes](#attributes)).
- `DFMT0` and `DFMT1` are templates for bus masters, see [MDAC resource attributes](#mdac-resource-attributes).

Rules for all macros:

| Rule | Perl |
|---|---|
| A macro can be redefined; the new value applies to the lines after the redefinition. This is how `OWNER:` and `DATA:` get a different meaning in each DOM or LM section. | Yes |
| Macros can use other macros (multi-level expansion). | Yes |
| A macro that names no resource is an *attribute template* (for example `OWNER:` above): its attributes are applied to the resource usage line that uses it. | Yes |
| A macro that names resources defines a *macro resource*: it groups resources under one name (see [Resource definition lines](#resource-definition-lines)). | Yes |
| A macro with an empty value (`PD_ANA:`) marks the API resource of that name as automatic: it is not assigned when it appears on resource usage lines. The imx-sm device files list these macros under the heading "Automatic resources". These are different from the [automatic resources](#automatic-resources) that SMCT creates itself (`LMM_<n>`, `SYS`, ...). | Yes |

### Attributes

| Form | Example | Notes |
|---|---|---|
| `key=value` | `did=4` | `key` must match `[a-z0-9_]+` |
| `key="quoted value"` | `name="AP-S"` | The quotes are removed. Spaces are allowed inside quotes, but a comma inside quotes is replaced with a space and multiple spaces are reduced to one: `desc="a, b"` gives `a b`. Perl does the same. |
| bare word | `secure`, `default`, `test`, `nodbg` | A flag |

| Rule | Perl |
|---|---|
| Enumerated values (`safe=`, `auto=`, `reaction=`, `type=`, `check=`, ...) are lowercase. An uppercase value is reported as an error, for example `Unknown LMM react type 'GRP_RESET'`. | **Differs**: Perl also accepts uppercase values, for example `reaction=GRP_RESET`, `auto=BOTH` and `check=J1850` in imx-sm `configs/simu.cfg` |

If an attribute appears twice on a line with different values, SMCT uses the first value and logs an error.

Unknown atoms are handled differently on command lines and on resource usage lines:
- On a command line, an atom that the command does not use produces the warning `Unexpected parameters on command ...` for most commands.
- On a resource usage line, an atom that starts with a lowercase letter and is not used by the resource is ignored silently, so a misspelled attribute such as `nodgb` (for `nodbg`) gets no message. Any other atom (starting with an uppercase letter, a digit or punctuation) that names no resource logs the warning `Unknown command/assignment` (see [Resource usage lines](#resource-usage-lines)).

### Numbers and ranges

| Format | Example | Perl |
|---|---|---|
| Decimal | `did=4` | Yes |
| Hexadecimal | `begin=0x020200000` | Yes |
| Binary `0b...` | `begin=0b100000001000000000000000000000` | **No**: Perl fails on TRDC addresses (`invalid address beginning` for an MBC, `unknown TRDC register` for an MRC) and passes `BOARD` values through unchanged |
| Size units `K`, `M`, `G` (×1024, ×1024², ×1024³) | `size=256K`, `blksize=8K` | Yes |
| Range `a-b` | `did=0-15`, `MDAC_A16C=0-2` | Yes |

The formats an attribute accepts depend on the attribute:

| Accepted formats | Attributes |
|---|---|
| Decimal, hexadecimal, binary, size units | The four predefined `BOARD` keys, MAILBOX `sma=`, CPU `sema=`, MDAC `sid=`, TRDC `begin=`/`size=`, MBC `origin=`/`blksize=` |
| Decimal, hexadecimal | All other numeric attributes, for example LM `did=`/`boot=`, MODE `msel=`, SCMI_AGENT `dup=`, MAILBOX `mu=`, CHANNEL `db=`, DEBUG `did=`, TRDC `end=`, MBC `nblks=`, and the orders and arguments of `start=`/`stop=` |
| Decimal only | DOM `did=`, the `TRDC_CONFIG_<x>` attributes, MRC `nrgns=`/`big=`, TRDC `clr=` |

A value in a format that its attribute does not accept, for example `boot=0b10` on `LM` or `did=0x5` on `DOM`, usually stops the parsing of the whole CFG (see [Error handling](#error-handling)). **Known limitation.**

---

## Command summary

**Used in** names the kind of CFG file (see [Overview](#overview)) that contains the command in the CFG files that ship with imx-sm: `Board CFG`, `Device CFG`, or `Board and device CFG`. SMCT does not check which kind of file a command is in. The FuSa commands are not used in imx-sm; the CFG export writes them into the board section.

The commands are grouped and ordered like the sections of this document. **Role** is explained in [Configuration structure](#configuration-structure).

| Group | Command | Role | Used in | Purpose | Perl |
|---|---|---|---|---|---|
| File structure | [`include`](#include) | Inclusion | Board and device CFG | Include another CFG file | Yes |
| File structure | [`NAME:`](#macros) | Definition | Board and device CFG | Define a macro | Yes |
| Project and board | [`MAKE`](#make) | Setting | Board CFG | Select the device, board and build tool; set make variables | Yes |
| Project and board | [`DOX`](#dox) | Setting | Board CFG | Set the Doxygen name and description of the configuration | Yes |
| Project and board | [`BOARD`](#board) | Setting | Board CFG | Set a board define (debug UART, PMIC I2C, custom value) | Yes |
| Functional safety | [`FUSA_DEF`](#fusa_def) | Setting | Board CFG | Define a functional-safety configuration value | **No**: Perl ignores it |
| Functional safety | [`FUSA_TASK`](#fusa_task) | Setting | Board CFG | Define a functional-safety periodic task | **No**: Perl ignores it |
| Partitioning | [`DOM<n>`](#domn) | Section | Board and device CFG | Start a domain section | **Differs**: Perl requires `name=` |
| Partitioning | [`LM<n>`](#lmn) | Section | Board CFG | Start a logical machine section | **Differs**: Perl has no default for `did=` |
| Partitioning | [`MODE`](#mode) | Element of the LM | Board CFG | Add a boot mode (mSel) to the current LM | Yes |
| Communication | [`SCMI_AGENT<n>`](#scmi_agentn) | Section in the LM | Board CFG | Start an SCMI agent section in the current LM | **Differs**: Perl requires `name=` |
| Communication | [`MAILBOX`](#mailbox) | Element of the agent | Board CFG | Set the mailbox of the current agent | Yes |
| Communication | [`CHANNEL`](#channel) | Element of the mailbox | Board CFG | Add an SMT/SCMI channel pair to the current mailbox | **Differs**: `rpc=` and `notify=` |
| Resources | [Resource usage lines](#resource-usage-lines) | Assignment | Board and device CFG | Assign resources and their attributes to the current owner | **Differs**: SMCT-only attributes, per-protocol permissions, start/stop details |
| Resources | [`LMM_<n>`, `BASE_AGENT_<n>`, `BASE_<n>`, `SYS`, `FUSA`](#automatic-resources) | Assignment | Board CFG | Assign automatic API resources | Yes |
| Resources | [Resource definition lines](#resource-definition-lines) | Definition | Device CFG | Define macro resources from API resources and MBC, MRC, MDAC, DFMT and BCTRL tokens | Yes |
| Device | [`TRDC_CONFIG_<x>`](#trdc_config_x) | Setting | Device CFG | Set the parameters of a TRDC instance | Yes |
| Device | [`BCTRL_CONFIG_<x>`](#bctrl_config_x) | Setting | Device CFG | Enable a block-control instance | Yes |
| Device | [`MIX`](#mix) | Setting | Device CFG | Declare a MIX | Yes |
| Device | [`DEBUG`](#debug) | Setting | Device CFG | Mark a domain as the debug domain | Yes |

---

## Project and board commands

### MAKE

**Role:** Setting. Selects the device, board and build tool of the configuration and loads the API resources of the device and board.

```
MAKE    soc=MIMX95, board=mcimx95evk, build=gcc_cross
```

| Attribute | Required | Value | Perl |
|---|---|---|---|
| `soc=` | Yes; without all three of `soc=`, `board=`, `build=`, `MAKE` loads no SoC model and no API resources (only `var=` is applied), so the lines that use API resources fail | Device folder name under `devices/`, for example `MIMX95`, `simu` | **Differs**: Perl uses each attribute on its own; without `build=` it only omits the build tool makefile |
| `board=` | Yes; see `soc=` | Board folder name under `boards/` | **Differs**: see `soc=` |
| `build=` | Yes; see `soc=` | Build tool makefile name under `sm/makefiles/`, for example `gcc_cross`, `gcc_simu` | **Differs**: see `soc=` |
| `var=NAME` | No; repeatable | Make variable `NAME ?= 1` | Yes |
| `var=NAME\|VALUE` | No; repeatable | Make variable `NAME ?= VALUE`. More than one `\|` is reported as an error and the variable is not set. | Yes |

Notes:
- `MAKE` loads the SoC model and parses the SM FW device and board headers, which create the API resources (`CLK_*`, `PD_*`, `BRD_SM_*`, ...). Put it before the `include` of the device CFG and before any line that uses API resources.
- Make variable names and values are generated in uppercase: `var=foo|bar` gives `FOO ?= BAR`. Perl does the same.
- A missing device or board folder is an error that stops the parsing of the current file. `configtool.pl` does not check the folders.

### DOX

**Role:** Setting. Sets the Doxygen name and description of the configuration.

```
DOX     name=MX95EVK, desc="i.MX95 EVK Configuration Data"
```

| Attribute | Required | Value | Perl |
|---|---|---|---|
| `name=` | Yes; warning if missing, and the whole `DOX` line is not used | Configuration name, used in the generated Doxygen | Yes |
| `desc=` | Yes; warning if missing, then empty | Quoted description | Yes |

### BOARD

**Role:** Setting. Sets one board define per line, written as one `KEY=VALUE` pair.

```
BOARD               DEBUG_UART_INSTANCE=2
BOARD               DEBUG_UART_BAUDRATE=115200
BOARD               I2C_INSTANCE=1
BOARD               I2C_BAUDRATE=400000
```

| Key | Meaning | Default | Perl |
|---|---|---|---|
| `DEBUG_UART_INSTANCE` | Debug UART instance | `-1` | **Differs**: Perl default `0` |
| `DEBUG_UART_BAUDRATE` | Debug UART baud rate | `-1` | **Differs**: Perl default `115200` |
| `I2C_INSTANCE` | PMIC I2C instance | `-1` | **Differs**: Perl default `0` |
| `I2C_BAUDRATE` | PMIC I2C baud rate | `-1` | **Differs**: Perl default `100000` |
| any other `KEY` | Generated as `#define BOARD_<KEY> <VALUE>` | Not generated | **Differs**: Perl also accepts `-`, `.`, `/`, `"` and `\|` in `VALUE`, and ignores a `KEY` with lowercase letters |

Rules:
- SMCT generates all four predefined keys. A key that the CFG does not set is generated as `-1U`, without a warning. **Known limitation.** Set all four keys.
- `KEY` and `VALUE` are words (`[A-Za-z0-9_]`). `VALUE` ends at the first other character, and the rest is dropped without a warning: `BOARD MYKEY=1.5` gives `#define BOARD_MYKEY 1`. **Known limitation.**
- A `BOARD` line without a `KEY=VALUE` pair stops SMCT with a Python traceback. **Known limitation.**

A `BOARD` line ends the current section. Resource usage lines after it and before the next `DOM` or `LM` belong to no owner and are dropped without a message. **Known limitation.** **Differs**: in Perl, a `BOARD` line does not end the section; the lines after it still belong to the current owner.

---

## Functional safety commands (SMCT only)

These commands generate `config_fusa.h`. SMCT always writes `config_fusa.h`, even when the CFG has no FuSa commands. `configtool.pl` ignores them: it produces no `config_fusa.h` and its other output is the same as without these lines.

### FUSA_DEF

**Role:** Setting. Defines one functional-safety configuration value, generated as `#define FUSA_<NAME>` in `config_fusa.h`.

```
FUSA_DEF  WATCHDOG_TIMEOUT=5000, comment="Watchdog timeout in ms"
FUSA_DEF  MAX_RECOVERY_ATTEMPTS=3, comment="Max recovery attempts"
FUSA_DEF  SAFETY_LEVEL="SIL2", comment="Safety integrity level"
```

| Attribute | Required | Value | Perl |
|---|---|---|---|
| `NAME=VALUE` | Yes; must be the first atom after `FUSA_DEF`, otherwise the line is ignored | `NAME` is a word (`[A-Za-z0-9_]`). `VALUE` is a word or a quoted string; an unquoted `VALUE` ends at the first character that is not a word character, without a warning (**Known limitation**), so quote other values. A numeric literal (decimal or hexadecimal, optionally with a C suffix such as `U`, even when quoted) is generated as a number: `5000` gives `5000U`, `0x10` gives `0x10`. Anything else is generated as a quoted string. | **No**: Perl ignores it |
| `comment=` | No | Quoted comment for the generated define | **No**: Perl ignores it |

A duplicate `NAME` is reported as an error. A `FUSA_DEF` line with nothing after the keyword stops SMCT with a Python traceback. **Known limitation.**

### FUSA_TASK

**Role:** Setting. Defines one functional-safety periodic task in `config_fusa.h`.

```
FUSA_TASK  task=FUSA_WATCHDOG_CHECK, period=10ms, type=handler, comment="Watchdog check task"
FUSA_TASK  task=FUSA_DIAG_REPORT, period=1s, type=thread, comment="Diagnostic report task"
```

| Attribute | Required | Value | Perl |
|---|---|---|---|
| `task=` | Yes; the line is ignored if missing | Task name | **No**: Perl ignores it |
| `period=` | Yes; warning if missing, invalid or 0, then 0 | Number with an optional unit: `ms` (default), `s`, `sec`, `min`, `hr`, `hour`, `hrs`, `hours`, `day`, `days`. Fractions are allowed (`1.5s`). | **No**: Perl ignores it |
| `type=` | No; default `handler` | `handler` or `thread` | **No**: Perl ignores it |
| `comment=` | No | Quoted comment | **No**: Perl ignores it |

A duplicate `task=` name is reported as an error.

---

## Partitioning commands

### DOM\<n\>

**Role:** Section. Creates a domain. The resource usage lines that follow belong to it until the next `DOM`, `LM` or `BOARD`.

```
DOM0                name="ELE", did=0
DOM9                name="Debug", did=9
```

| Attribute | Required | Value | Perl |
|---|---|---|---|
| `did=` | Yes; if missing, an error is reported and the line is ignored | Domain ID, decimal only. Must be within the domain range of the device (0 to the number of domains - 1); otherwise the parsing of the current file stops. | Yes |
| `name=` | No; the domain has no name | Domain name | **Differs**: Perl requires it and stops with `missing DOM name` |

`did=` identifies the domain; the number `<n>` in the keyword is only a label. A second `DOM` line with the same `did=` continues the existing domain; its `name=` is ignored.

### LM\<n\>

**Role:** Section. Creates a logical machine. The `MODE`, `SCMI_AGENT`, and resource usage lines that follow belong to it until the next `LM`, `DOM` or `BOARD`; resource usage lines after an `SCMI_AGENT` belong to that agent.

`LM0` is the System Manager itself. Validation reports an error unless it has `name="SM"`, the SM domain ID (`did=2`), `boot=1`, `rpc=none` and no `skip`, and a warning unless it has `safe=feenv`. **Differs**: Perl stops on each of these, including `safe=`, and also when an LM other than `LM0` is named `SM`.

```
LM0                 name="SM", rpc=none, boot=1, did=2, safe=feenv
LM1                 name="M7", rpc=scmi, boot=2, skip=1, did=4, safe=seenv
LM2                 name="AP", rpc=scmi, boot=3, skip=1, did=3, default
```

| Attribute | Required | Value | Perl |
|---|---|---|---|
| `name=` | Yes; if missing, an error is reported and the line is ignored | LM name; must be unique | **Differs**: Perl accepts an LM without a name |
| `did=` | No; default `<n>` | Domain ID. Must be within the domain range of the device and not used by another DOM or LM; otherwise the parsing of the current file stops. The default often collides with a domain of the device CFG (`LM1` gets did 1, which is `DOM1` on MIMX95), so set `did=` explicitly. | **Differs**: without `did=`, Perl generates an invalid domain ID (`.domId = <invalid>U`) |
| `rpc=` | No; default `none` | `none`, `scmi` | Yes |
| `boot=` | No; the SM does not boot the LM in mSel 0 | Boot order for mSel 0, starting at 1 | Yes |
| `skip=` | No; default `0` | `1`: in mSel 0, an LM that cannot be booted (for example, because it has no image) is skipped without a boot error | Yes |
| `rtime=` | No; no boot time is set | Boot time in µs, relative to the start of the LM boot loop | Yes |
| `safe=` | No; default `nseenv` | `nseenv`, `feenv`, `seenv` | Yes |
| `group=` | No; default `0` | LM group number | Yes |
| `auto=` | No; default `none` | Auto-boot condition: `none`, `button`, `rtc`, `both` | Yes |
| `default` | No; flag, not set | Default LM. If several LMs have it, validation reports a warning and only the last one is used. | Yes |

An invalid `rpc=`, `safe=` or `auto=` value is reported as an error and the default is used.

LM numbers must start at 0 and have no gaps; otherwise, validation reports an error.

### MODE

**Role:** Element of the current LM. Adds a boot mode (mSel) to the LM. Resource usage lines with `msel=<n>` and `start=`/`stop=` fill its start/stop sequence (see [Start and stop sequences](#start-and-stop-sequences)).

```
LM1                 name="M7", rpc=scmi, boot=2, skip=1, did=4, safe=seenv
MODE                msel=1, boot=2
```

| Attribute | Required | Value | Perl |
|---|---|---|---|
| `msel=` | Yes; if missing, parsing of the current file stops | mSel index | **Differs**: Perl accepts a `MODE` without `msel=` and applies `boot=` to the last mSel |
| `boot=` | No; the SM does not boot the LM in this mSel | Boot order in this mSel, starting at 1 | Yes |
| `skip=` | No; default `0` | `1`: in this mSel, an LM that cannot be booted is skipped without a boot error, as for `LM<n>` | Yes |

`MODE` outside an LM section causes parsing of the current file to stop.

---

## Communication commands

### SCMI_AGENT\<n\>

**Role:** Section in the current LM. Creates an SCMI agent of the LM. The `MAILBOX`, `CHANNEL` and resource usage lines that follow belong to it, until the next `SCMI_AGENT`, `LM`, `DOM` or `BOARD`. The API resources an agent owns are the ones the agent may use through SCMI.

```
SCMI_AGENT0         name="M7"
SCMI_AGENT1         name="AP-S", secure
SCMI_AGENT2         name="AP-NS", dup=0
```

| Attribute | Required | Value | Perl |
|---|---|---|---|
| `name=` | Yes; warning if missing, then the name `AGENTSCMI_AGENT<n>` (**Known limitation**) | Agent name | **Differs**: Perl stops with `missing agent name` |
| `secure` | No; flag, not set | Secure agent | Yes |
| `dup=<m>` | No; the agent has its own resources | Copy the resources of `SCMI_AGENT<m>`. `<m>` must be a lower-numbered agent that already exists. An agent with `dup=` has no resource usage lines of its own: each one is reported as an error (`Cannot assign resource ... to duplicated agent ...`). | **Differs**: Perl also accepts a higher-numbered agent |

Notes:
- `dup=` that names the agent itself (`SCMI_AGENT2 dup=2`) is not reported. The agent copies its own empty resource list, and its resource usage lines are reported as errors. **Known limitation.** Perl treats such a `dup=` as if it were missing.
- `SCMI_AGENT` outside an LM section stops the parsing of the current file.
- The agent inherits `did` and `safe` from its LM.
- For each agent, SMCT creates the automatic resource `BASE_AGENT_<n>`. It is not assigned to the agent by itself; assign it with a resource usage line such as `BASE_AGENT_0 ALL`.
- Agent numbers must start at 0 and have no gaps; otherwise, validation reports an error. An agent without any assigned resource gets a validation warning.

### MAILBOX

**Role:** Element of the current agent. Sets the mailbox of the agent; the `CHANNEL` lines that follow are added to it.

```
MAILBOX             type=mu, mu=9, test=8, priority=high
MAILBOX             type=loopback
```

| Attribute | Required | Value | Perl |
|---|---|---|---|
| `type=` | Yes; if missing, parsing of the current file stops | `mu` or `loopback`. Any other value stops the parsing of the current file. | Yes |
| `mu=` | Yes for `type=mu`; if missing, SMCT uses MU `-1` without an error (**Known limitation**) | MU instance | Yes |
| `sma=` | No; default: the MU's SRAM | Shared memory address (`type=mu` only); must fit in 32 bits, otherwise SMCT reports an error and uses the default | Yes |
| `test=` | No; not used by the SCMI unit tests | Mailbox instance used by the SCMI unit tests | Yes |
| `priority=` | No; default `normal` | MU interrupt priority: `critical`, `very_high`, `high`, `above_normal`, `normal`, `below_normal`, `low`, `very_low` | Yes |

`MAILBOX` outside an agent section or a second `MAILBOX` in the same agent causes parsing of the current file to stop.

### CHANNEL

**Role:** Element of the current agent's mailbox. Adds a transport channel and the SCMI channel on top of it to the mailbox.

```
CHANNEL             db=0, xport=smt, check=crc32, rpc=scmi, type=a2p, \
                    test=default
CHANNEL             db=1, xport=smt, check=crc32, rpc=scmi, \
                    type=p2a_notify, notify=24
```

| Attribute | Required | Value | Perl |
|---|---|---|---|
| `xport=` | Yes; if missing, parsing of the current file stops | `smt`. Any other value stops the parsing of the current file. | Yes |
| `db=` | Yes; if missing, an error is reported and 0 is used | Doorbell index | **Differs**: Perl stops with `no doorbell` |
| `check=` | No; default `none` | SMT payload CRC: `none`, `xor`, `j1850`, `crc32` | Yes |
| `rpc=` | Yes; if missing, parsing of the current file stops | `scmi`. Any other value stops the parsing of the current file. | **Differs**: Perl accepts a `CHANNEL` without `rpc=` |
| `type=` | Yes; if missing, an error is reported and the channel is dropped | `a2p`, `a2p_fast`, `p2a`, `p2a_notify`, `p2a_priority`. Any other value stops the parsing of the current file. | Yes |
| `sequence=` | No; default `none` | `none`, `token` | Yes |
| `test=` | No; not the default test channel | `default` marks the default channel for SCMI unit tests | Yes |
| `notify=` | No; default `20` | Notification buffer depth in words, generated as `SM_SCMI_MAX_NOTIFY` | **Differs**: SMCT uses the largest `notify=` of all channels (at least 20); Perl uses the last one |

`CHANNEL` outside an agent section, or before the `MAILBOX` of the current agent, stops the parsing of the current file.

Validation checks the channels of every agent in an LM with `rpc=scmi` and reports an error unless the agent has:
- at least one `a2p` channel,
- exactly one `p2a_notify` channel,
- at most one `p2a_priority` channel.

The configuration also needs at least one channel with `test=default`; otherwise, validation reports an error.

---

## Resource usage lines

**Role:** Assignment. A resource usage line uses resources that already exist: it assigns them to the current owner (DOM, LM or agent). Any line that is neither a command nor a macro definition is a resource usage line. It names atomic resources, macro resources (see [Resource definition lines](#resource-definition-lines)) or attribute templates (see [Macros](#macros)); the remaining atoms are attributes.

```
OWNER:              perm=rw, api=all          # attribute template definition, not a usage line
DATA:               perm=rw                   # attribute template definition, not a usage line
M33P                OWNER                     # macro resource
LPUART3             OWNER, test               # macro resource
CLK_A55             ALL                       # atomic resource (API)
DDR                 DATA, begin=0x080000000, end=0x87FFFFFFF, nodbg
```

Each atom is looked up as a macro resource, then as an atomic resource name, then as the raw CFG token of a resource (for example `MBC_D0=2.0-63`). An atom that does not start with a lowercase letter and matches no resource, or matches more than one, logs `Unknown command/assignment`. A resource usage line before the first section is reported as `Invalid resource assignment`; for lines after a `BOARD` line, see [BOARD](#board).

Assigning the same resource twice to one owner with compatible attributes merges the attributes into one assignment.

### API resource attributes

API resources are SM FW resources exposed through SCMI (`CLK_*`, `PD_*`, `PERF_*`, `SENSOR_*`, `BRD_SM_*`, `FAULT_*`, `CPU_*`, ...). They come from the SM FW headers that `MAKE` loads.

| Attribute | Applies to | Value | Perl |
|---|---|---|---|
| `api=` | All API resources | SCMI permission: `none`, `get`, `notify`, `set`, `priv`, `exclusive`, `all`. An unknown value stops the parsing of the current file. | Yes |
| `api=0` | All API resources | Same as `api=none` | **No**: Perl does not accept it |
| `test` | All API resources | Generate SCMI unit tests for the resource | Yes |
| `test=true` / `test=false` | All API resources | Same as `test`, with an explicit value | **No**: Perl ignores it |
| `reaction=` | `FAULT_*` | Required; if missing, parsing of the current file stops. `none`, `sys_reset`, `sys_shutdown`, `grp_reset`, `grp_shutdown`, `lm_reset`, `lm_shutdown`, `board`, `fusa` | Yes |
| `lm=` | `FAULT_*` | Target LM of the reaction; default: the current LM | Yes |
| `sema=` | CPU resources | Semaphore address | Yes |

```
FAULT_M7_LOCKUP     OWNER, reaction=lm_reset
A55P                OWNER, sema=0x442313F8
```

An API resource on a usage line without `api=` and without `test` is not assigned, except in these cases, where it is assigned:
- in `LM0`, `LM0` agents and DOM sections, every listed API resource is assigned;
- a `FAULT_*` resource with `reaction=`;
- a CPU resource with `sema=`.

### Start and stop sequences

Each LM has a start sequence, executed when the LM is booted, and a stop sequence, executed when the LM is shut down. Each step of a sequence is one command on one API resource: power a domain on, set a clock, start a CPU, and so on. The steps are defined by `start=` and `stop=` on resource usage lines in the LM section. This example from `configs/mx95evk.cfg` is the start/stop setup of the A55 LM:

```
LM2                 name="AP", rpc=scmi, boot=3, skip=1, did=3, default
...
# Start/Stop (mSel=0)

VOLT_ARM            start=1|1, stop=9
PD_A55P             start=2, stop=8, test
PD_A55C0            stop=7
PD_A55C1            stop=6
PD_A55C2            stop=5
PD_A55C3            stop=4
PD_A55C4            stop=3
PD_A55C5            stop=2
PERF_A55            start=3|3
CPU_A55C0           start=4
CPU_A55P            stop=1

# Start/Stop (mSel=1)

VOLT_ARM            msel=1, start=1|1, stop=9
PD_A55P             msel=1, start=2, stop=8
...                 (the same steps as for mSel 0, each with msel=1;
                     mSel 2 follows with msel=2)
```

The LM starts by setting the ARM voltage mode (`VOLT_ARM`, argument 1), powering on the A55 platform domain (`PD_A55P`), setting the A55 performance level (`PERF_A55`, argument 3) and starting core 0 (`CPU_A55C0`). The stop sequence stops the A55 platform CPU (`CPU_A55P`), powers off the core domains and then the platform domain, and runs the `VOLT_ARM` voltage command last. That step has no argument, so it sets voltage mode 0: the SM FW reads the mode from arg 1, which is 0 when the step has no argument (`sm/lmm/lmm_sys.c`).

| Attribute | Value | Perl |
|---|---|---|
| `start=<order>[\|arg1[\|arg2...]]` | Adds a step to the start sequence. `<order>` (1-100) is the position: steps run in ascending order. Values after `\|` are the arguments of the command (see the table below). | Yes |
| `stop=<order>[\|arg1[\|arg2...]]` | The same for the stop sequence. Start and stop are numbered independently. | Yes |
| `msel=<n>` | The mSel (boot mode) the step belongs to; default `0`. Each mSel has its own sequences, so a step needed in several mSels is written once per mSel. An mSel used here also counts in `SM_LM_NUM_MSEL` when it has no `MODE` line. | **Differs**: Perl counts only the mSels declared with `MODE` |
| `test` | Generate an SCMI unit test for the resource, as on other resource usage lines | Yes |

Steps can be defined only on the API resource types in the following table. The command and its arguments follow from the resource type:

| Resource | Command | Start | Stop |
|---|---|---|---|
| `PD_*` | `LMM_SS_PD` | Power on the domain | Power off the domain |
| `PERF_*` | `LMM_SS_PERF` | Set the performance level to arg 1 | Same as start |
| `CLK_*` | `LMM_SS_CLK` | Each argument below the number of clocks of the device selects the clock parent; a larger argument sets the rate in Hz. Then enable the clock. | Disable the clock |
| `CPU_*` | `LMM_SS_CPU` | Start the CPU | Stop the CPU |
| `VOLT_*` | `LMM_SS_VOLT` | Set the voltage mode to arg 1 | Same as start |
| `RST_*` | `LMM_SS_RST` | Reset the domain: bit 0 of arg 1 = assert/negate, bit 1 of arg 1 = toggle, arg 2 = reset state (default cold) | Same as start |
| `CTRL_*`, `BRD_SM_CTRL_*` | `LMM_SS_CTRL` | Set the control to the arguments | Same as start |

Rules:
- A start/stop line is not a resource assignment: the resource is not assigned to the LM or agent, and an `api=` on the same line is ignored. Write the permission on a separate line. **Differs**: on a line inside an `SCMI_AGENT` section, Perl also sets the permission for that agent.
- The steps belong to the current LM, even when the line is inside an `SCMI_AGENT` section.
- An `<order>` outside 1-100 stops the parsing of the current file. **Differs**: Perl accepts it.
- Number the steps of each sequence 1, 2, 3, ... without gaps. Validation reports:
  - an error for two steps of the same sequence and mSel with the same `<order>` (`Duplicate start order ...` or `Duplicate stop order ...`). Both steps are generated, in file order. **Differs**: Perl sorts them by the text of the entry, so `CPU_1` comes before `PD_4`.
  - an error for one resource at several orders of the same sequence.
  - a warning for unused orders (`Non-consecutive start sequence ...`).
- Several resources on one line each get a step with the same `<order>`, so they are reported as duplicates. Write one resource per line.

SMCT generates the sequences into `config_lmm.h`: one entry per step in `SM_LM_START_DATA` and `SM_LM_STOP_DATA`, grouped by LM and sorted by `<order>`, then by mSel. The `.start` and `.stop` fields of each LM point to the LM's first entry (1-based). For example, these lines in LM1:

```
PD_4                start=1, stop=3
CPU_1               start=2, stop=1
CLK_2               start=3|1|500, stop=2
```

generate this start list:

```
#define SM_LM_START_DATA \
    {.lmId = 1U, .mSel = 0U, .ss = LMM_SS_PD, .rsrc = DEV_SM_PD_4}, \
    {.lmId = 1U, .mSel = 0U, .ss = LMM_SS_CPU, .rsrc = DEV_SM_CPU_1}, \
    {.lmId = 1U, .mSel = 0U, .ss = LMM_SS_CLK, .rsrc = DEV_SM_CLK_2, \
     .numArg = 2, .arg[0] = 1U, .arg[1] = 500U, },
```

### TRDC resource attributes

MBC and MRC resources (peripherals and memories behind a TRDC checker) take TRDC permissions.

| Attribute | Value | Perl |
|---|---|---|
| `perm=` | Required; if missing or unknown, an error is reported and the resource is not assigned. Access template: `0`, `none`, `sec_r`, `secpriv_rx`, `secpriv_rw`, `secpriv_rwx`, `sec_rw`, `rw`, `sec_rwx`, `ro`, `nspriv_r`, `ns_r`, `nspriv_rw`, `nspriv_rwx`, `full` | Yes |
| `begin=` | Start address of a sub-range; must fit in 32 bits | Yes |
| `end=` | Inclusive end address; converted to `size`. Used only with `begin=`. | Yes |
| `size=` | Size of the sub-range; takes precedence over `end=`. Used only with `begin=`. | **Differs**: in Perl, `end=` takes precedence over `size=` |
| `nodbg` | MRC resources only: no access for the debug domain | Yes |
| `nodbg=true` | Same as `nodbg` | **No**: Perl ignores it |
| `clr=` | MRC resources: number of regions to clear, decimal only; a value above the MRC's `nrgns` logs a warning | Yes |
| `dom_clr_unused` or `dom_clr_unused=true` | Write an explicit no-access entry for every other domain | **No**: Perl ignores it |
| `dom_exclusive` or `dom_exclusive=true` | Report a validation error if another domain (except the debug domain) gets this resource | **No**: Perl ignores it |
| `did=<a>[-<b>]` | Instead of assigning the resource, set its default permission (with `perm=`, `begin=`, `size=`) for the domain range | Yes |

```
M33_TCM_SYS         DATA, begin=0x020200000, size=256K
DDR                 READONLY, begin=0x080000000, end=0x08AFFFFFF, nodbg
TRDC_A              did=0-15, perm=0
```

SMCT-only example:

```
M33_TCM_SYS         DATA, begin=0x020200000, size=256K, dom_clr_unused
OCRAM               DATA, begin=0x020480000, size=352K, dom_exclusive
```

### MDAC resource attributes

MDAC resources are bus masters. Their attributes set the master domain assignment.

| Attribute | Value | Perl |
|---|---|---|
| `mdid=` | Master domain ID; default: the owner's domain. `none` skips the MDAC entry. | Yes |
| `sa=` | Secure attribute: `secure`, `nonsecure`, `bypass`; default `bypass` | Yes |
| `pa=` | Privilege attribute: `user`, `privileged`, `bypass`; default `bypass`. Core masters have no privilege field, so `pa=` has no effect on them. | Yes |
| `sid=` | Stream ID; default 0 | Yes |
| `kpa=` | Keep privilege attribute; default 1 when the stream ID is 0, otherwise 0 | **Differs**: Perl uses default 0 whenever `sid=` is given, including `sid=0` |

```
DFMT0:              sa=secure
DFMT1:              sa=secure, pa=privileged
ACCESS:             perm=sec_rw, api=none, mdid=none
```

`DFMT0` and `DFMT1` are macros, defined per DOM or LM section, that the resource definitions reference (see [MDAC](#mdac)). They supply `sa=`/`pa=` for core masters (`DFMT0`) and other masters (`DFMT1`).

`ACCESS` is an attribute template from `configs/mx937alt.cfg`. It gives TRDC access (`perm=`) without an SCMI permission and, with `mdid=none`, without an MDAC entry, for example for the `GIC`.

### Automatic resources

**Role:** Assignment. Resource usage lines with API resources that SMCT creates itself, so they need no resource definition line and no SM FW header. The JSON configuration lists them under `AutomaticResources`. Do not confuse them with the API resources that an empty macro marks as automatic (see [Macros](#macros)).

```
LMM_2                     ALL
SYS                       ALL
FUSA                      ALL
```

| Resource | Meaning | Perl |
|---|---|---|
| `LMM_<n>` | Permission on the LMM protocol for LM `<n>`. Created for each `LM<n>`, and on first use if missing. | Yes |
| `BASE_<n>`, `BASE_AGENT_<n>` | Permission on the BASE protocol for agent `<n>`. `BASE_AGENT_<n>` is created for each `SCMI_AGENT<n>`; `BASE_<n>` is created on first use. | Yes |
| `SYS` | System protocol | Yes |
| `FUSA` | FuSa protocol | Yes |

---

## Resource definition lines

**Role:** Definition. A resource definition line defines a resource; resource usage lines then assign it to owners. It is a macro definition (`NAME: ...`) that names resources. It defines the macro resource `NAME`, which groups the listed API resources (power domain, clocks, ...) and the atomic resources that SMCT creates from the TRDC and BCTRL tokens on the line. Device CFG files define each peripheral or memory this way, and a board CFG uses it by name, for example `M33P OWNER`.

The TRDC and BCTRL tokens are recognized **only on resource definition lines**. On a resource usage line, a token matches only if a definition line has already created that resource.

```
FSB:                PD_AON, MBC_A0=1.1
MU_ELE0:            PD_AON, MBC_A0=1.2, DFMT1, MDAC_A1=0
M33_TCM_SYS:        PD_AON, MBC_A1=1, origin=0x20200000, nblks=32, \
                    blksize=8K
M33_ROM:            PD_AON, MRC_A0=0, nrgns=8
DDR:                PD_DDR, MRC_N0=0, nrgns=16, big=1
M33P:               CLK_M33, CLK_M33SYSTICK, PERF_M33, CPU_M33P, \
                    DFMT0, MDAC_A16C=0-2, BCTRL_A_IPG_DEBUG=0x8, \
                    BCTRL_W_IPG_DEBUG=0x2C, BCTRL_W_IPG_DEBUG_2=0x4C
```

`<x>` is the TRDC or BCTRL instance letter (`A`, `W`, `N`, ...), `<m>` the MBC, MRC or MDA index.

### MBC

| Token | Meaning | Perl |
|---|---|---|
| `MBC_<x><m>=<mem>` | Whole memory `<mem>` of MBC `<m>` | Yes |
| `MBC_<x><m>=<mem>.<blk>` | One block | Yes |
| `MBC_<x><m>=<mem>.<b1>-<b2>` | Block range | Yes |
| `origin=`, `nblks=`, `blksize=` | Memory model of the MBC memory (base address, block count, block size). Used only when all three are present. | Yes |

### MRC

| Token | Meaning | Perl |
|---|---|---|
| `MRC_<x><m>=<n>` | Memory region checker `<m>`. The imx-sm device files always write `<n>` as `0`. | Yes |
| `nrgns=` | Number of regions of the MRC. It can be set only once per MRC; a second value stops the parsing of the current file (`... cannot be re-configured once defined`). | Yes |
| `big=` | `1` stores the region addresses shifted right by 4 bits; the imx-sm device files use it for DDR | Yes |

### MDAC

| Token | Meaning | Perl |
|---|---|---|
| `MDAC_<x><m>=<w>` | MDA register `<w>` of master `<m>` | Yes |
| `MDAC_<x><m>=<w1>-<w2>` | Register range | Yes |
| `MDAC_<x><m>C=...` | `C` suffix: core master. The suffix decides the register format: with `C` the DFMT0 (core) format, without it the DFMT1 format. | Yes |
| `DFMT0`, `DFMT1` | Names the attribute template (defined per owner) that supplies `sa=`/`pa=` for this master. It does not change the register format; by convention, core masters name `DFMT0` and other masters `DFMT1`. | Yes |

### BCTRL IPG_DEBUG

| Token | Meaning | Perl |
|---|---|---|
| `BCTRL_<x>_IPG_DEBUG=<v>` | On a CPU resource: offset of the CPU's first IPG_DEBUG register. On a peripheral: bit mask in that register. | Yes |
| `BCTRL_<x>_IPG_DEBUG_<n>=<v>` | The same for IPG_DEBUG register `<n>` (`_2` is the second register) | Yes |

---

## Device CFG commands

These commands are used in the device CFG files.

### TRDC_CONFIG_\<x\>

**Role:** Setting. Sets the parameters of TRDC instance `<x>` in the chip model.

```
TRDC_CONFIG_A       ndid=16, nmstr=5, nmrc=1, nmbc=2
```

The same TRDC with the optional attributes (an alternative to the line above, not a second line):

```
TRDC_CONFIG_A       ndid=16, nmstr=5, nmrc=1, nmbc=2, kpaen=0, sidsz=0
```

| Attribute | Required | Value | Perl |
|---|---|---|---|
| `ndid=` | Yes; if missing, parsing of the current file stops | Number of domains | Yes |
| `nmstr=` | Yes; if missing, parsing of the current file stops | Number of masters | Yes |
| `nmbc=` | Yes; if missing, parsing of the current file stops | Number of MBCs | Yes |
| `nmrc=` | Yes; if missing, parsing of the current file stops | Number of MRCs | Yes |
| `kpaen=` | No; default `1` | Keep-privilege-attribute enable | Yes |
| `sidsz=` | No; default `6` | Stream ID width in bits | Yes |

Rules:
- An unknown TRDC letter stops the parsing of the current file.
- Write one `TRDC_CONFIG_<x>` line per TRDC instance. A second line for an instance that is already configured is reported as an error (`... cannot be re-configured`) and ignored.
- The line is checked against the MBCs and MRCs of the TRDC that earlier lines already use. If an earlier resource definition line uses more MBCs than `nmbc=` or more MRCs than `nmrc=`, the line is reported as an error (`... MBC unit exists out of 'nmbc' range`) and the TRDC stays unconfigured.

### BCTRL_CONFIG_\<x\>

**Role:** Setting. Enables block control `<x>`. No attributes. Perl: Yes.

```
BCTRL_CONFIG_A
```

### MIX

**Role:** Setting. Declares a MIX of the device.

```
MIX                 name=CAMERA
```

| Attribute | Required | Value | Perl |
|---|---|---|---|
| `name=` | Yes; if missing, an error is reported and the line is ignored | MIX name | Yes |

### DEBUG

**Role:** Setting. Marks an existing domain as the debug domain.

```
DOM9                name="Debug", did=9
DEBUG               did=9
```

| Attribute | Required | Value | Perl |
|---|---|---|---|
| `did=` | Yes; if missing, parsing of the current file stops | ID of an existing domain that becomes the debug domain. An unknown ID stops the parsing of the current file. | Yes |

The debug domain gets access to the MBC resources and to the MRC resources that are not marked `nodbg`.

---

## SMCT and Perl differences

This section is an index of the items that the sections above mark with **No**, **Differs** or **Known limitation**. The details are in the linked sections.

### SMCT-only features

`configtool.pl` ignores these features or fails on them:

| Feature | Section |
|---|---|
| `FUSA_DEF`, `FUSA_TASK` commands and `config_fusa.h` | [Functional safety commands](#functional-safety-commands-smct-only) |
| `api=0`, `test=true` / `test=false` | [API resource attributes](#api-resource-attributes) |
| `dom_clr_unused`, `dom_exclusive`, `nodbg=true` | [TRDC resource attributes](#trdc-resource-attributes) |
| Binary literals `0b...` | [Numbers and ranges](#numbers-and-ranges) |

### Perl-only features (not supported by SMCT)

| Feature | Perl behavior | SMCT behavior |
|---|---|---|
| Per-protocol permissions on resource usage lines (`clk=get`, `pd=set`, ...) | Sets the SCMI permission for that protocol (`clk=get` generates `.clkPerms[...] = SM_SCMI_PERM_GET`) | Ignored silently; only `api=` sets SCMI permissions |

Why per-protocol permissions are not needed in SMCT:
- Every API resource belongs to exactly one protocol, and Perl expands `api=<perm>` into `<protocol>=<perm>` for every protocol. For a single resource, `api=get` therefore generates the same permission as `clk=get` or `pd=get`.
- They make a difference only on a line that names resources of several protocols, because they allow a different permission per protocol on that line. In SMCT, write one line per resource instead; the output is the same as with the Perl form.
- None of the CFG files that ship with imx-sm (`configs/`, `devices/`, `boards/`) use per-protocol permissions.

Perl form:

```
PD_5 CLK_1          clk=get, api=all
```

SMCT form, same output:

```
PD_5                api=all
CLK_1               api=get
```

### Behavior differences

| Topic | Section |
|---|---|
| Error reporting: SMCT continues, Perl stops at the first error | [Error handling](#error-handling) |
| Uppercase enumerated values (`reaction=GRP_RESET`, `auto=BOTH`, `check=J1850`) | [Attributes](#attributes) |
| Comment line that ends in `\`; `#` inside a quoted value | [Lines, comments and continuation](#lines-comments-and-continuation) |
| Binary values in `BOARD` | [Numbers and ranges](#numbers-and-ranges) |
| `MAKE` without all of `soc=`, `board=`, `build=` | [MAKE](#make) |
| `BOARD` key defaults; `VALUE` characters; lowercase `KEY`; resource usage lines after a `BOARD` line | [BOARD](#board) |
| `DOM<n>` without `name=` | [DOM\<n\>](#domn) |
| `LM<n>` without `name=` or `did=`; checks of `LM0` | [LM\<n\>](#lmn) |
| `MODE` without `msel=` | [MODE](#mode) |
| `SCMI_AGENT<n>` without `name=`; `dup=` naming a higher-numbered agent | [SCMI_AGENT\<n\>](#scmi_agentn) |
| `CHANNEL` without `db=` or `rpc=`; several `notify=` values | [CHANNEL](#channel) |
| `api=` on a start/stop line; steps with the same order; order outside 1-100; `msel=` without `MODE` | [Start and stop sequences](#start-and-stop-sequences) |
| TRDC `size=` and `end=` on the same line | [TRDC resource attributes](#trdc-resource-attributes) |
| MDAC `kpa=` default with `sid=0` | [MDAC resource attributes](#mdac-resource-attributes) |

### Known limitations

Current SMCT behavior that is not intended and may change in a later release:

| Limitation | Section |
|---|---|
| A value in a number format that the attribute does not accept stops the parsing of the whole CFG | [Numbers and ranges](#numbers-and-ranges) |
| A predefined `BOARD` key that is not set is generated as `-1U` | [BOARD](#board) |
| `BOARD` values and unquoted `FUSA_DEF` values are cut at the first character that is not a word character, without a warning | [BOARD](#board), [FUSA_DEF](#fusa_def) |
| A `BOARD` or `FUSA_DEF` line without a value stops SMCT with a Python traceback | [BOARD](#board), [FUSA_DEF](#fusa_def) |
| Resource usage lines after a `BOARD` line are dropped without a message | [BOARD](#board) |
| `SCMI_AGENT<n>` without `name=` gets the name `AGENTSCMI_AGENT<n>` | [SCMI_AGENT\<n\>](#scmi_agentn) |
| `dup=` that names the agent itself is not reported | [SCMI_AGENT\<n\>](#scmi_agentn) |
| `MAILBOX type=mu` without `mu=` uses MU `-1` without an error | [MAILBOX](#mailbox) |
| Macro expansion also replaces the macro name inside longer words on the same line | [Processing order](#processing-order) |
| SMCT can return exit code 0 although the parsing of a file or of the whole CFG stopped | [Error handling](#error-handling) |

---

## Parser details

This section describes how SMCT processes a CFG file. It explains several rules of the sections above.

### Processing order

1. **Line assembly.** Continuation lines are joined with a space. Comment and blank lines are skipped. Comments are removed only in step 4, so a comment line that ends in `\` also comments out the next line.
2. **Macro expansion.** Every atom that names an attribute template or an empty macro is replaced by the macro value, repeatedly until nothing changes. Atoms that name a macro resource stay on the line; the resource is looked up in step 7, and the `DFMT0`/`DFMT1` template it names is added to the line. Commas become spaces and whitespace is collapsed, even inside quoted values. Expansion also runs on an inline comment.
   The replacement is a plain text replacement on the whole line: when a line uses a macro, its name is also replaced inside longer words on that line. With `ALL: api=all`, the line `CLK_ALLX ALL` becomes `CLK_api=allX api=all`. **Known limitation.** Do not give a macro a name that is part of another name used on the same line.
3. **include.** An `include` line parses the included file immediately, then continues with the next line.
4. **Inline comment removal.** Everything from the first `#` onward is removed, even when the `#` is inside a quoted value.
5. **Macro definition.** A `NAME: value` line defines a macro. This check comes before the command check, so `LM1: ...` is a macro, not a command.
6. **Command dispatch.** The first atom is matched against the command keywords. A command line is consumed by its handler. Lines that start with the automatic resources `LMM_<n>` or `BASE_<n>` are an exception: a handler creates the resource if it is missing, and the line then continues as a resource usage line.
7. **Resource assignment.** All other lines assign resources to the current owner (see [Resource usage lines](#resource-usage-lines)).

### Two passes

With `-c`, SMCT reads the CFG file and all its includes twice:

1. **Pre-processing pass.** Only `LM<n>` and `SCMI_AGENT<n>` act. They create the automatic resources `LMM_<n>` and `BASE_AGENT_<n>`, so lines can use them before the LM or agent that defines them. Macros and assignments are skipped.
2. **Command pass.** Everything else.

With `-l` (device data loading), SMCT first loads the SoC model and the SM FW headers, then parses `devices/<soc>/configtool/device.cfg` once. `MAKE` has no effect there.

### Owner context

| Command | Current DOM | Current LM | Current agent |
|---|---|---|---|
| `DOM<n>` | set | cleared | cleared |
| `LM<n>` | cleared | set | cleared |
| `SCMI_AGENT<n>` | cleared | kept | set |
| `BOARD` | cleared | cleared | cleared |

Resource usage lines go to the most recently set owner. After a `BOARD` line there is no owner until the next `DOM` or `LM`, and resource usage lines are dropped without a message (see [BOARD](#board)). `MODE` and `start=`/`stop=` use the current LM, so they also work inside an agent section. `MAILBOX` and `CHANNEL` use the current agent. `include` does not change the context.

### Error handling

SMCT logs most problems and continues, so that validation can report all problems of the configuration in one run. `configtool.pl` stops at the first error (`exit 1`).

| Error type | Effect |
|---|---|
| Logged error or warning | Parsing continues. The entry is printed and, with `--store_log`, also written to `error_log.json` (see [Error log](readme.md#error-log)). |
| Command error (for example `Unsupported MAILBOX type`, `The MODE needs to be assigned to LM`) | Logged as `CRITICAL`. The rest of the **current file** is skipped; a file that includes it continues after the `include`. |
| Invalid number (for example `did=0x5` on `DOM`, `boot=0b10` on `LM`, see [Numbers and ranges](#numbers-and-ranges)) | Logged as `CRITICAL`. Parsing of the **whole CFG** stops; validation and generation still run on what was parsed. |
| Line without the value its command needs (a bare `BOARD` or `FUSA_DEF`) | SMCT stops with a Python traceback. **Known limitation.** |

After a command error or an invalid number, SMCT can still return exit code 0. **Known limitation.** Check the output, or `error_log.json` with `--store_log`, for `CRITICAL` and `ERROR` entries.

### Tracking of user changes

SMCT records whether each domain and resource assignment comes from the top-level CFG file or from an included file (for example the device CFG). The JSON configuration and the CFG export use this to separate user settings from device defaults. LMs and agents always count as user settings.

---

## Complete example

A minimal board CFG for the simulation target, with one LM besides the SM and one SCMI agent. The LM uses only mSel 0, so it needs no `MODE` line; its start sequence powers on a domain and starts a CPU, and its stop sequence reverses this. Place the file in `<SM FW root>/configs/`.

```
# Build: device, board and build tool
MAKE    soc=simu, board=simu, build=gcc_simu
DOX     name=MINIMAL, desc="Minimal simulation configuration"
include ../devices/simu/configtool/device.cfg

# Board defines
BOARD               DEBUG_UART_INSTANCE=0
BOARD               DEBUG_UART_BAUDRATE=115200
BOARD               I2C_INSTANCE=0
BOARD               I2C_BAUDRATE=100000

# Common permission macros
ALL:                api=all

# SM itself (LM0)
LM0                 name="SM", rpc=none, boot=1, did=2, safe=feenv
SYS                 ALL

# Application LM with one SCMI agent
LM1                 name="APP", rpc=scmi, boot=2, did=3

# Start/Stop (mSel=0): power on the domain, then start the CPU
PD_4                start=1, stop=2
CPU_1               start=2, stop=1

SCMI_AGENT0         name="APP"
MAILBOX             type=loopback
CHANNEL             db=0, xport=smt, rpc=scmi, type=a2p, test=default
CHANNEL             db=1, xport=smt, rpc=scmi, type=p2a_notify

LMM_1               ALL
SYS                 ALL
```

The resource names depend on the device; see `devices/<soc>/configtool/*.cfg` and the SM FW headers for the names available on each device.
