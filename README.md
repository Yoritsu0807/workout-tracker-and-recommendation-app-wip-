# Workout Tracker & Recommendation System

A Python phone app for logging workouts, visualising training progress, and getting rule-based exercise recommendations. Built with Flet and SQLite.

> Semester project — AIML Engineering, COER University.

## Features

- **Workout logging** – log each set as average weight and reps
- **You choose the day** – pick what to train (e.g. chest + legs); the app doesn't force a split on you
- **Exercise recommendations** – rule-based suggestions and custom workouts for the muscle groups you select
- **Body silhouette** – a figure on the home screen based on the user's body mass
- **Today's workout chart** – a circular progress chart showing the current session
- **User login** – account-based access so each user's data stays separate
- **Demo databases** – two ready-made profiles to try the app instantly:
  - Male, 90 kg, 6 months of lifting experience
  - Female, 3 months of training experience

### Planned

- Meal tracker

## Tech Stack

| Layer | Technology |
|-------|------------|
| Language | Python |
| UI | Flet |
| Database | SQLite |
| Recommendations | Rule-based logic |

## Project Structure

```
workout-tracker/
├── screens/     # UI screens (home, workout, login, ...)
├── logic/       # Recommendation rules and workout calculations
├── database/    # SQLite models and queries
├── data/        # Exercise data and demo databases
├── assets/      # Images, silhouettes, icons
├── docs/        # Project report and documentation
├── tests/       # Unit tests
├── main.py      # App entry point
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.10+
- pip

### Installation

```bash
git clone https://github.com/<your-username>/workout-tracker.git
cd workout-tracker
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install flet
```

### Run

```bash
# Desktop window
python main.py

# In the browser
flet run --web main.py
```

### Demo Login

Use one of the bundled demo profiles to explore the app without entering data. See `data/` for the demo databases and credentials.

## How Recommendations Work

The recommendation engine is rule-based rather than machine-learned. Based on the muscle groups you pick for the day, it suggests exercises and set/rep structures informed by established training principles on volume, progression, and recovery.

## Reference Material

Training and nutrition logic draws on the following books, used with the authors' permission:

- *The Training Mechanics*
- *The Bulk Theory*
- *The Reset Method*
- *Simply Delicious*

## Testing

```bash
python -m pytest tests/
```

## Roadmap

- [ ] Meal tracker
- [ ] Progress history and charts over time
- [ ] Export workout data

## Author

**Kshitij Singh Bisht (Yori)**
2nd-year AIML Engineering, COER University

## License

Add a license of your choice (e.g. MIT) before publishing. Note that the reference books are used with permission and are not covered by this license.
