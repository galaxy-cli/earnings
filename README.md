# Earnings and Budgeting Tool

A compact Python CLI tool for calculating pay breakdowns across hourly, bi-weekly, monthly, and yearly periods (or custom week counts for hourly pay) and evaluating monthly rent or commute expenses against net earnings.

## Usage

Make the script executable and run it directly:

```bash
chmod +x earnings.py
./earnings.py --all
```

Or invoke it with Python:

```bash
python3 earnings.py --all
```

### Flags

| Flag | Arguments | Description |
| --- | --- | --- |
| `--hr` | `RATE HOURS` | Calculate earnings breakdown from an hourly rate and weekly hours (`Hourly`, `Bi-Weekly`, `Monthly`, and `Yearly` or `<N> Weeks`) |
| `--wk` | `WEEKS` (optional) | Calculate hourly earnings over a custom number of weeks (prompts if omitted; sets `Monthly` to 4 weeks) |
| `--yr` | `PAY` | Calculate earnings breakdown from a monthly or annual amount (`Hourly`, `Bi-Weekly`, `Monthly`, `Yearly`) |
| `--exp` | `TYPE ...` | Calculate expenses (`rent` or `commute` / `com`), optionally paired with `--hr` or `--yr` |
| `--all` | None | Prompt `[y/N]` through each calculation module interactively |
| `--help` | None | Show help message and exit |

### Expense Types (`--exp`)

* **`rent` (`r`):** Splits monthly rent across `roommates + 1` ways (`Rent Cost (Solo)` for `0` roommates, or `Rent Cost (Split N Ways)` otherwise) and compares against net earnings across periods.
* **`commute` (`com`, `c`):** Defaults commute cost to monthly (`Commute Cost (mo)`) and compares commute cost and net earnings across periods.

### Examples

```bash
# Hourly rate breakdown ($28.50/hr at 40 hrs/wk)
./earnings.py --hr 28.50 40

# Hourly rate with custom week count (4 weeks = monthly basis, or prompt for weeks)
./earnings.py --hr 22 35 --wk 4
./earnings.py --hr 22 35 --wk 52
./earnings.py --hr --wk

# Annual breakdown from shorthand input
./earnings.py --yr 75k/yr

# Annual earnings with monthly commute cost (using shorthand `com`)
./earnings.py --yr 65k/yr --exp com 342

# Hourly earnings with monthly commute cost
./earnings.py --hr 28.50 40 --exp com 342/mo

# Hourly earnings with --wk and commute cost (week-based scaling)
./earnings.py --hr 24 39 --wk 4 --exp com 378

# Annual earnings with solo rent
./earnings.py --yr 60k/yr --exp rent 2400 0

# Interactive walkthrough of all modules
./earnings.py --all
```

## Input Formats

Numeric prompts and smart pay fields accept flexible formats:

* **Shortcuts & commas:** `$28.50`, `60,000`, `75k` (`75000`)
* **Monthly/yearly units:** `mo` / `/mo` / `month` / `monthly`, `yr` / `/yr` / `year` / `yearly`
* **Missing time unit:**
* Earnings prompts (`Annual Earnings`, `Monthly Earnings`) ask whether a bare figure is `/mo` or `/yr`.
* Expense prompts (`Rent (mo)`, `Commute Cost (mo)`) default to monthly (`/mo`) when no unit is specified.



## Table Output

* **Standalone `--hr` or `--yr`:** Prints `Period | Earnings` across `Hourly`, `Bi-Weekly`, `Monthly`, and `Yearly` (or `<N> Weeks` when `--wk` is used, with `Monthly` calculated as 4 weeks).
* **Chained `--hr` or `--yr` with `--exp`:** Prints a single combined table (`Period | Earnings | Rent Cost (...) | Net Earnings` or `Period | Earnings | Commute Cost | Net Earnings`). Without `--wk`, expense figures are populated on `Monthly` and `Yearly`; with `--wk`, earnings and weekly-scaled expenses (`expense_mo / 4`) are calculated across `Hourly`, `Bi-Weekly`, `Monthly` (4 weeks), and `<N> Weeks`.
* **Negative amounts:** Formatted with a leading minus sign before the dollar sign (for example, `-$154`).