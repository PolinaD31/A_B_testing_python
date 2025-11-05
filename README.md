# Cookie Cats A/B Test Analysis

## Overview
This project analyzes an A/B test for the mobile game **Cookie Cats**, comparing player retention when the first content gate is placed at level **30** versus **40**. 
The goal is to understand how gate placement affects short-termand longer-term retention.

- **Control**: `gate_30`
- **Treatment**: `gate_40`

## Data
- userid: A unique number that identifies each player.
- version: Whether the player was put in the control group (gate_30) or the group with the moved gate (gate_40).
- sum_gamerounds: The number of game rounds played by the player during the first 14 days after install.
- retention_1: Did the player come back and play 1 day after installing?
- retention_7: Did the player come back and play 7 days after installing?

**Data Source:** [Mobile Game A/B Testing Dataset on Kaggle](https://www.kaggle.com/datasets/yufengsui/mobile-games-ab-testing/data)
