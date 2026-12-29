# Earnings and Budgeting Tool

A compact Python CLI tool for calculating pay breakdowns across hourly, bi-weekly, monthly, and yearly periods and evaluating monthly rent or commute expenses against net earnings.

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
| :--- | :--- | :--- |
| `--hr` | `RATE HOURS` | Calculate earnings breakdown from an hourly rate and weekly hours (`Hourly`, `Bi-Weekly`, `Monthly`, `Yearly`) |
| `--yr` | `PAY` | Calculate earnings breakdown from a monthly or annual amount (`Hourly`, `Bi-Weekly`, `Monthly`, `Yearly`) |
| `--exp` | `TYPE ...` | Calculate expenses (`rent` or `commute` / `com`), optionally paired with `--hr` or `--yr` |
| `--all` | None | Prompt `[y/N]` through each calculation module interactively |
| `-h`, `--help` | None | Show help message and exit |

### Expense Types (`--exp`)

* **`rent` (`r`):** Splits monthly rent across `roommates + 1` ways (`Rent Cost (Solo)` for `0` roommates, or `Rent Cost (Split N Ways)` otherwise) and compares against net earnings across periods.
* **`commute` (`com`, `c`):** Defaults commute cost to monthly (`Commute Cost (mo)`) and compares commute cost and net earnings across periods.

### Examples

```bash
# Hourly rate breakdown ($28.50/hr at 40 hrs/wk)
./earnings.py --hr 28.50 40

# Annual breakdown from shorthand input
./earnings.py --yr 75k/yr

# Annual earnings with monthly commute cost (using shorthand `com`)
./earnings.py --yr 65k/yr --exp com 342

# Hourly earnings with monthly commute cost
./earnings.py --hr 28.50 40 --exp com 342/mo

# Annual earnings with solo rent
./earnings.py --yr 60k/yr --exp rent 2400 0

# Interactive walkthrough of all modules
./earnings.py --all
```

## Input Formats

Numeric prompts and smart pay fields accept flexible formats:

* **Shortcuts & commas:** `\$28.50`, `60,000`, `75k` (`75000`)
* **Monthly/yearly units:** `mo` / `/mo` / `month` / `monthly`, `yr` / `/yr` / `year` / `yearly`
* **Missing time unit:**
  * Earnings prompts (`Annual Earnings`, `Monthly Earnings`) ask whether a bare figure is `/mo` or `/yr`.
  * Expense prompts (`Rent (mo)`, `Commute Cost (mo)`) default to monthly (`/mo`) when no unit is specified.

## Table Output

* **Standalone `--hr` or `--yr`:** Prints `Period | Earnings` across `Hourly`, `Bi-Weekly`, `Monthly`, and `Yearly`.
* **Chained `--hr` or `--yr` with `--exp`:** Prints a single combined table (`Period | Earnings | Rent Cost (...) | Net Earnings` or `Period | Earnings | Commute Cost | Net Earnings`) with expense figures populated on `Monthly` and `Yearly` and net earnings calculated across periods.
* **Negative amounts:** Formatted with a leading minus sign before the dollar sign (for example, `-\$154`).