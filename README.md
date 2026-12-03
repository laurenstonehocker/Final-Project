# Is the Ikon Pass worth it?

This Python script helps you decide whether to buy an Ikon Pass for Copper, Steamboat and Arapahoe Basin. It uses past snowpack and El Niño / La Niña data to estimate how many good snow days you will get.

## How to run

```bash
pip install numpy pandas matplotlib scipy requests
python ski_pass_decision.py
```

It asks how many days you can ski. You can also use these options:

```bash
python ski_pass_decision.py --days 8
python ski_pass_decision.py --days 20 --split 8,6,6   # Copper, Steamboat, A-Basin
python ski_pass_decision.py --demo                    # fake data, no internet
```

## How it decides

The pass is worth it if you plan 10 or more days. With fewer days, your predicted good days must beat both an average year and the break-even point (pass price divided by day ticket price).

## Output

It prints a verdict and saves charts in the `ski_pass_plots` folder.

## Keep in mind

The results are rough estimates. Check the pass and ticket prices at the top of the script, since some are placeholders. If the data download fails, the script uses fake data, so watch for the `[WARNING]` message.
