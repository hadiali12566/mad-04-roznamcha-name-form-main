# Roznamcha: Week 4 Starter (Step 2)

This is Roznamcha, the course app of Mobile Application Development. You build it one step a week from week 3 to week 15, in this repository. This week is step 2: the name form and the home screen.

This project needs Flutter 3.50.0 or newer.

## Get This Week's Files

Choose one of the two paths. The handout explains both, step by step.

**Continue.** You already have a `roznamcha` repo, and its week 3 tests pass. Commit your work first. Then open a terminal in your repo's folder and run these commands, one at a time:

```bash
git remote add week4 https://github.com/hackingwithflutter/mad-04-roznamcha-name-form.git
git fetch week4
git checkout week4/main -- .
git commit -m "Week 4: add the step 2 starter"
```

The template's version of every file replaces yours. Files that only you have, such as `screenshot.png`, stay.

**Restart.** You have no working `roznamcha` repo. Make a new `roznamcha` repo from this template, as the handout says.

## How to Run

1. Connect your Android phone using USB Debugging or Wireless Debugging.
2. Open a terminal in this folder and run these commands:

```bash
flutter pub get
flutter run
```

The first build takes several minutes.

## Your Tasks

Read these files first, in this order:

1. `lib/main.dart`
2. `lib/app_flow.dart`
3. `lib/screens/welcome_screen.dart`
4. `lib/screens/name_form_screen.dart`
5. `lib/screens/home_screen.dart`

Then complete all six TODOs according to the assignment handout:

- TODO 1 in `welcome_screen.dart`
- TODO 2 in `app_flow.dart`
- TODO 3 to 5 in `name_form_screen.dart`
- TODO 6 in `app_flow.dart`

## Tests

Run the tests with this command:

```bash
flutter test
```

There are 23 tests in four files.

**All tests passed successfully!**

## My Screenshot

This is my Roznamcha home screen displaying a personalized greeting with my own name.

![My Roznamcha Home Screen](screenshot.png)

### Additional Screenshots

**Welcome Screen**

![Welcome Screen](screenshot/screen1.png)

**Name Form Screen**

![Name Form Screen](screenshot/screen2.png)

**Home Screen**

![Home Screen](screenshot/screen3.png)

## AI Note

I used AI assistance to understand Flutter code, troubleshoot errors, configure Android wireless debugging, and complete the assignment.

## Next Weeks

Keep this repository. From week 5, each handout tells you how to add that week's starter files to it, the same way.