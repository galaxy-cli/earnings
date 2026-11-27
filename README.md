# earnings

A command-line income and rent-budgeting calculator with smart shorthand input parsing (`k`, `/wk`, `/mo`, `/yr`), interactive fallbacks, and auto-sized boxed tables.

## Features

- **Hourly & Annual Pay Breakdowns:** Converts pay across hourly, weekly, bi-weekly, monthly, and yearly periods (assuming a 52-week year and a 40-hour workweek for annual conversions).
- **Rent Split & Cash Flow:** Calculates per-person rent share for solo or shared housing, shows remaining monthly cash balance and percentages, and warns if rent share exceeds income.
- **Smart Input Parsing:** Accepts shorthand like `75k/yr`, `$28.50`, `40`, or `/mo`, and prompts for a period unit when a bare pay figure is entered.
- **CLI Arguments & Interactive Prompts:** Pass values directly on the command line or omit them to answer prompts interactively, with graceful `Ctrl+C` handling.

## Installation

Save the script as `earnings` (or `earnings.py`), make it executable, and place it on your `PATH` (for example, `~/.local/bin/earnings`):

```bash
chmod +x ~/.local/bin/earnings
```

Requires **Python 3.10+** (uses built-in union type hints such as `str | None`). No third-party packages are required.

## Usage

Run with a module flag or `--all`:

```bash
earnings --all
earnings --hourly-rate 28.50 40
earnings --annual-rate 75k/yr
earnings --monthly-rent 60k/yr 2400 1
earnings --help
```

### Options

| Flag | Arguments | Description |
| :--- | :--- | :--- |
| `--hourly-rate` | `[RATE HOURS]` | Calculate pay breakdown from an hourly rate and workweek hours |
| `--annual-rate` | `[PAY]` | Calculate pay breakdown from an annual, monthly, or weekly figure |
| `--monthly-rent` | `[INCOME RENT ROOMMATES]` | Calculate rent split and remaining monthly cash flow |
| `--all` | — | Prompt to run each calculation module in sequence |
| `-h`, `--help` | — | Show help message and usage examples |

### Input Shorthand & Prompts

- **Shorthand multipliers & units:** Values like `75k`, `4.5k`, `$2,400/mo`, or `500/wk` are parsed automatically.
- **Unit prompts:** When `get_any_pay` receives a bare amount without a time unit, it asks whether the figure is for `/wk`, `/mo`, or `/yr` (accepting `wk`, `mo`, `yr`, full names, single-letter shortcuts `w`/`m`/`y`, or slash-prefixed forms).
- **Fallback behavior:** Invalid CLI tokens print a warning (`[!]`) and fall back to an interactive prompt rather than crashing.