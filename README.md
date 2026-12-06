# Macro and Nutrition Tracker

A text-menu Python program for logging meals, tracking daily calorie and macro goals, and reviewing eating patterns with a Pandas report. Built with basic Python, data structures, OOP, and Pandas.

## Features

- Custom classes: `FoodItem`, `Meal`, and `UserProfile`
- 12 preset foods, plus custom food entry
- Input validation, so bad entries do not crash the menu
- Daily progress against calorie, protein, carb, and fat goals
- Optional demo data: 28 meals across November 19-25, 2026
- Pandas report: daily summary, weekly averages, and macro split
- Meal log saved to `meal_log.csv` and loaded again the next time the program starts

## How to run

1. Open `FINAL_Pair_Programming_Project_MM_MW_JO.ipynb` in Google Colab.
2. Choose **Runtime > Run all**.
3. Answer the prompts in the last cell.

Colab deletes session files when the runtime ends. To keep your meals, download `meal_log.csv` after choosing option 5, and upload it to the Colab files panel before the next run.

## Menu options

| Option | What it does |
|---|---|
| 1. Set / Update Daily Goals | Enter calorie, protein, carb, and fat targets |
| 2. Log a Meal | Pick a date, add preset or custom foods with a number of servings, then finish or cancel the meal |
| 3. View Today's Progress & Remaining Macros | Shows today's meals, totals, and how much of each goal is remaining or over |
| 4. Generate Pandas Analytics Report | Prints the report described below |
| 5. Save & Exit | Saves the meal log to `meal_log.csv` and closes the menu |

Dates are entered as `YYYY-MM-DD`. Press Enter at the meal date prompt to use today's date.

## Pandas report

- **Daily summary:** total calories, protein, carbs, and fat for each logged date, plus `cal_diff` (positive means over the calorie goal, negative means under it)
- **Weekly averages:** mean daily calories, protein, carbs, and fat for the 7 most recent logged days
- **Macro split:** percentage of calories from protein (4 kcal per gram), carbs (4 kcal per gram), and fat (9 kcal per gram), across all logged days

## Saved data

`meal_log.csv` has one row per food, with these columns after the row number:

`date`, `meal_type`, `food_name`, `calories`, `protein`, `carbs`, `fat`, `meal_number`

`meal_number` keeps separate meals apart when the file is loaded. Meals you log yourself have the meal type "Meal". The demo meals are labeled Breakfast, Lunch, Dinner, and Snack.

## Notes and limits

- One user per meal log. Names and goals are not saved, so they are entered each run.
- The report compares every day with the current goals.
- Saving replaces the earlier `meal_log.csv`.
- Demo data only loads into an empty history, so it is skipped if a saved log was loaded at startup.
- Preset and demo nutrition values are examples for a class project. Use food-label values for real tracking.
