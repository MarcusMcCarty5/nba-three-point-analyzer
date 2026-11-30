# NBA Three-Point Strategy Analyzer

## Project Overview

The NBA Three-Point Strategy Analyzer is a Python project that evaluates the effectiveness of three-point shooting on both the offensive and defensive sides of basketball. Using NBA team statistics, the program will analyze how three-point production and three-point defense relate to team success and winning percentage. The goal is to determine whether offensive three-point shooting or defensive three-point prevention has a stronger relationship with winning.

## The Problem

Three-point shooting has become an increasingly important part of modern NBA basketball. However, a team's success may depend on more than just how many three-pointers it makes.

This project investigates the relationship between three-point offense, three-point defense, and overall team success. Specifically, it examines whether making more three-pointers, shooting a higher percentage, or limiting opponents' three-point production has a stronger relationship with winning.

By comparing offensive and defensive statistics across all 30 NBA teams, the project aims to identify trends in how three-point performance relates to regular-season wins.

## How It Works

The program uses three CSV files containing NBA team statistics:

- `offense.csv` – Offensive three-point statistics.
- `defense.csv` – Opponent three-point statistics.
- `records.csv` – Team wins and losses.

The program processes the data using Pandas:

1. Reads the three CSV files.
2. Cleans the team names and removes league-average rows.
3. Combines offensive, defensive, and team record statistics into one dataset.
4. Calculates offensive, defensive, and net three-point statistics.
5. Calculates correlation coefficients to measure the relationship between each statistic and total wins.
6. Generates scatterplots using Matplotlib to visualize the results.

The program creates separate visualizations for offensive, defensive, and net three-point performance. It also includes a playoff comparison that separates teams into playoff and non-playoff groups to examine differences in their net three-point percentage and total wins.

The correlation coefficients help identify relationships between three-point performance and winning, but they do not establish cause and effect.

### System Diagram

The following diagram illustrates how the program collects, processes, and analyzes NBA statistics.

![NBA Three-Point Strategy Analyzer System Diagram](docs/system-diagram.png)


## Installation and Setup

### Requirements

- Python 3.9 or newer
- pip

### 1. Clone the Repository

```bash
git clone https://github.com/MarcusMcCarty5/nba-three-point-analyzer.git
cd nba-three-point-analyzer
```

### 2. Create a Virtual Environment

```bash
python3 -m venv venv
```

### 3. Activate the Virtual Environment

On macOS or Linux:

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the Program

```bash
python3 main.py
```

The program reads the NBA statistics CSV files from the `data` directory, processes the statistics, calculates correlations, and generates scatterplots.

## MVP (Version 1.0)

The first version of this project will focus on collecting and analyzing NBA team statistics to compare offensive and defensive three-point performance.

The MVP will include:

- Collecting NBA team statistics through NBA Statistics CSV Files.
- Retrieving three-point attempts, makes, percentages, and winning percentages.
- Organizing and storing statistics in CSV files.
- Cleaning and preparing data using Pandas.
- Analyzing the relationship between offensive three-point performance and winning percentage.
- Analyzing the relationship between defensive three-point performance and winning percentage.
- Comparing offensive and defensive results to determine which has a stronger relationship with winning.
- Creating graphs and visualizations using Matplotlib.


## Example Run

After completing the installation steps, run:

```bash
python3 main.py
```

### Input

The program uses three CSV files:

- `data/offense.csv`
- `data/defense.csv`
- `data/records.csv`

### Output

The program:

- Combines the input statistics into `data/team_stats.csv`.
- Generates scatterplots comparing offensive, defensive, and net three-point statistics with team wins.
- Displays correlation coefficients on the visualizations.
- Generates an additional comparison of playoff and non-playoff teams.

The generated visualizations are saved in the `docs` and `team_comparison` directories.

## Future Plans (Version 2.0+)

After completing the MVP, I may expand the project with the following features:

- [ ] **Individual Player Analysis:** Incorporate individual player statistics to evaluate how specific players impact team success.
- [ ] **Multiple Season Analysis:** Analyze multiple NBA seasons to identify changes in three-point strategies over time.
- [ ] **Additional Visualizations:** Create more graphs to make statistical trends easier to understand.
- [x] **Team Strategy Comparisons:** Compare teams based on different three-point strategies and playing styles.

## Tech Stack

**Programming Language:**
- Python

**Libraries and Packages:**
- Pandas – Organizing, cleaning, and analyzing NBA statistics.
- NumPy – Performing mathematical calculations and statistical comparisons.
- Matplotlib – Creating graphs and visualizations.

**Data Storage:**
- CSV files – Storing collected and cleaned NBA statistics.

**External Data Source:**
- NBA Stats API – Retrieving team statistics, including offensive and defensive three-point performance. (Was not used for initial data collection)

**Development Tools:**
- Git and GitHub – Version control and project management.

## Project Documentation

- [Eisenhower Matrix](docs/eisenhower-matrix.pdf)
- [System Diagram](docs/system-diagram.pdf)

## Project Milestones

1. [x] Set up GitHub repository and Python environment.
2. [x] Connect to the NBA Stats API and retrieve team data. (Was not used, CSV files instead)
3. [x] Organize and store NBA statistics.
4. [x] Clean and prepare collected data.
5. [x] Analyze offensive three-point performance.
6. [x] Analyze defensive three-point performance.
7. [x] Compare offensive and defensive effectiveness.
8. [x] Create visualizations and finalize the program.

## Video Walkthrough

A video walkthrough demonstrating the NBA Three-Point Strategy Analyzer, including:

- The project's goal and problem statement.
- The three CSV input files.
- Running the program using `main.py`.
- Offensive, defensive, and net three-point scatterplots.
- The playoff vs. non-playoff team comparison.
- Key findings and conclusions.

**Video Link:** https://youtu.be/7IKsFjsX0KI
