# Thanos Snap Simulation

A simulation of Thanos's infamous snap from the Marvel universe, where half of all items are randomly eliminated with perfect balance.

## Description

Inspired by Avengers: Infinity War, this program simulates the "snap" that randomly eliminates exactly half of a given population, maintaining perfect balance as Thanos intended.

## Features

- **Perfect Balance**: Exactly 50% survive, 50% are eliminated
- **Random Selection**: Uses random shuffling for fairness
- **Works with Any Data**: Can snap lists of strings, numbers, objects, etc.
- **Visual Feedback**: Clear display of survivors vs eliminated

## Requirements

- Python 3.x
- Jupyter Notebook

## Usage

Open `thanos.ipynb` in Jupyter Notebook and run the cells. The notebook includes several examples:

1. Snapping on Marvel characters
2. Snapping on numbers
3. Custom population examples

## Notes

- If the population has an odd number of items, the extra item goes to the eliminated group
- Each run produces different results due to randomization
- The original list is not modified (a copy is used)

