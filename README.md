# AI Personal Trainer

A Python notebook that asks an LLM to write a weekly workout plan, then checks the plan with rule-based code before showing it. If the plan breaks a rule, the errors go back to the model to fix. Built as a course project (DATA 305).

The idea: let the LLM do the part it is good at (choosing and arranging exercises for a goal), and let plain code do the part that has to be correct (making sure the plan is valid).

## How it works

```mermaid
flowchart TD
    A[Your answers: goal, days, level, equipment, avoid-list] --> B[Filter the exercise database to exercises that fit you]
    B --> C[LLM drafts a weekly plan as JSON, using only those exercises]
    C --> D{Checker: rule-based code}
    D -- errors, up to 3 tries --> C
    D -- passes --> E[Show the plan and save it to my_workout.json]
    E --> F[Optional: add feedback notes and regenerate]
    F --> C
```

1. **Questions.** You give a goal, days per week (1-7), experience level, equipment, words to avoid in exercise names (for example `jump`), and optional notes.
2. **Exercise filter.** The notebook loads about 876 exercises and keeps only those that match your equipment and level and do not contain an avoided word. It shows the model up to 6 per muscle, compound lifts first. The model can only pick from this list, so it cannot invent exercises.
3. **Plan.** The model returns the plan as JSON: days, exercises, sets and reps.
4. **Checker.** `check_plan` rejects a plan if:
   - the number of days is not what you asked for
   - a day has fewer than 3 or more than 8 exercises, or repeats an exercise
   - an exercise is not in the allowed list
   - sets are not a whole number from 1 to 6, or reps are not a whole number from 1 to 30
   - it trains fewer than 5 different muscles (fewer if your equipment limits the choices)
5. **Retry.** The list of errors is sent back to the model. It gets up to 3 tries.
6. **Save and adjust.** The plan is saved to `my_workout.json`. A later cell loads it, takes your notes on how the workouts went (for example "replace the chin-ups"), and generates a new plan from them.

## Example output

A real run with goal "get stronger", 3 days a week, intermediate, no deadlifts:

```
Plan passed the checker on try 1.

Mon: Push
  - Decline Dumbbell Bench Press: 4 x 6
  - Cable Chest Press: 3 x 8
  - Cable Shoulder Press: 4 x 6
  - Close-Grip Dumbbell Press: 3 x 8
  - Dip Machine: 3 x 8

Wed: Pull
  - Chin-Up: 4 x 6
  - Bent Over Two-Dumbbell Row: 4 x 6
  - Full Range-Of-Motion Lat Pulldown: 3 x 8
  ...
```

## Run it

The notebook is written for Google Colab.

1. Open the notebook in Colab.
2. Download `exercises.json` from the `dist/` folder of [yuhonas/free-exercise-db](https://github.com/yuhonas/free-exercise-db) and upload it to the Colab file panel.
3. Add your OpenAI API key as a Colab secret named `Paid_Key` (key icon in the left sidebar), and allow notebook access to it.
4. Set `GEN_MODEL` in the setup cell to a model your account can use.
5. Run the cells from top to bottom and answer the questions.

Requires the `openai` package (the first cell installs it). Each plan costs a few API calls.

## Limitations

- **Rules, not quality.** The checker confirms a plan follows the rules. No coach has reviewed whether the plans are good, and I did not measure their quality.
- **No workout history.** This version saves only the latest plan. Adjusting it relies on the notes you type, not on logged sets and reps.
- **Equipment names must match the list shown.** Names that do not match are ignored.
- **Colab only.** The API key is read through `google.colab.userdata`.
- **Not medical advice.** It gives general fitness suggestions and does not handle injuries.

## Credits

- Exercise data: [free-exercise-db](https://github.com/yuhonas/free-exercise-db). See that repository for its license.
- Built with help from Claude (Anthropic) for debugging and code review.
