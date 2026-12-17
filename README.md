# Earnings and Budgeting Tool

A compact Python CLI tool for calculating pay breakdowns from hourly or annual earnings and splitting monthly rent against leftover earnings.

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
| `--hr` | `RATE HOURS` | Calculate earnings breakdown from an hourly rate and weekly hours |
| `--yr` | `PAY` | Calculate earnings breakdown from a weekly, monthly, or annual amount |
| `--rent` | `EARNINGS RENT ROOMMATES` | Calculate rent share, leftover earnings, and percentage of earnings |
| `--all` | None | Prompt `[y/N]` through each calculation module interactively |
| `-h`, `--help` | None | Show help message and exit |

### Examples

```bash
# Hourly rate breakdown ($28.50/hr at 40 hrs/wk)
./earnings.py --hr 28.50 40

# Annual breakdown from shorthand input
./earnings.py --yr 75k/yr

# Rent split with 1 roommate (split 2 ways)
./earnings.py --rent 60k/yr 2400 1

# Interactive walkthrough of all modules
./earnings.py --all
```

## Input Formats

Numeric prompts and smart pay fields accept flexible formats:

* **Shortcuts & commas:** `$28.50`, `60,000`, `75k` (`75000`)
* **Time units:** `wk` / `/wk` / `week` / `weekly`, `mo` / `/mo` / `month` / `monthly`, `yr` / `/yr` / `year` / `yearly`
* **Missing time unit:** If you enter a bare pay figure without a period (such as `5000`), the tool prompts you to pick `/wk`, `/mo`, or `/yr`

## Rent Breakdown Output

The `--rent` table compares your monthly earnings against your leftover earnings and your per-person share of rent (`roommates + 1` ways):

* `0` roommates displays `Rent (Solo)`
* `3` roommates displays `Rent (Split 4 Ways)`
* Rows appear in order: `Earnings`, `Leftover Earnings`, and the rent row, with percentages shown under `% of Earnings`