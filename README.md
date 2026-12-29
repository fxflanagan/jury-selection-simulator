# jury-selection-simulator
Simulating how jury selection rules affect composition of seated jury
# Jury Selection Simulator

How do the rules for picking a jury affect who ends up on it?

In most U.S. criminal jury trials, each side can remove a set number of prospective jurors without giving a reason. These are called peremptory challenges. This project simulates what happens to a group's seats on a 12-person jury when lawyers direct some of their strikes at that group, or at everyone else.

**[Open the notebook](jury_selection_simulator.ipynb)** to see the code, table and charts. Nothing needs to be installed to read it.

## What it compares

| Rule | How it works |
|---|---|
| Random draw | 12 jurors are drawn at random, with no strikes |
| Struck jury | Both sides see the whole panel and strike individuals until 12 are left |
| Strike and replace | Individuals are struck from the jury box and replaced by people not yet seen |
| Struck full jury | Several complete juries are drawn at random, and lawyers strike whole juries until one is left |

## Main findings

These use the notebook's default settings: a group that is 25% of the pool, each side directing half of its strikes and making the rest at random, with the State targetting the group, and the defesne trageting others.

| Rule | Average seats for the group | Juries with none |
|---|---|---|
| Random draw | about 3.0 | about 3% |
| Struck jury, 4 strikes each | about 2.2 | about 19% |
| Struck full jury, 4 strikes each | about 3.0 | about 1% |

- When lawyers strike individuals and target equally hard, a smaller group loses seats.
- Giving both sides the same number of strikes does not fix this.
- When lawyers strike whole juries, the group keeps its expected share if both sides target equally hard. If only one side targets, it does not.

## Try your own scenario

Open the notebook in an editor, edit the `scenario` block near the top, and run all cells. You can change the group's name, its share of the pool, whom each side targets and how strongly. It usually runs in about a minute.

To run it on your own computer, you need Python 3 and two packages:

```
pip install pandas matplotlib notebook
```

## Limits

This is a simplified model, not an estimate for any state or modeled to specific data. The targeting strengths are hypothetical, people differ only by group, every strike is used, and targeting is the same in every trial. Targeting describes a pattern of strikes, not any lawyer's intent. The notebook lists the full set of assumptions.

## Reference

The struck full jury is proposed in:

Francis X. Flanagan, "(Not) Canceling out the cross-section: Mitigating the effect of peremptory challenges on jury selection," *International Review of Law and Economics* 82 (2025), 106259.

## Author

Francis X. Flanagan
