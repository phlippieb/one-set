# Implementation plan

## Initial spec and setup

- [x] Define spec for MVP for dogfooding
- [x] Install dev tools
- [x] Add repo on github
- [x] Create blank Xcode project
- [x] Fix app target to only iOS
- [x] Add an App Store-valid app icon

## Models

- [x] Define (in spec) data models
- [x] Create Models Swift package
- [x] Implement persisted models
- [x] Implement computed model logic and mappings
- [x] Unit-test models
- [x] Integrate Models package in app project

## App Home

- [x] Seed app with dummy data
- [x] Limit dummy data seeding to debug builds
- [x] Render Home focus status cycle
- [x] Refine Home focus-cycle progress states
- [x] Render Home form cards
- [x] Render Home action cards and scaffold destinations

## Workout log

- [x] Render basic Workout Log rows
- [x] Group list by cycle, e.g. "Biceps focus (start date - end date)" - similar to the home screen
- [x] Render remaining data in rows
- [x] Make each full workout card tappable and present WorkoutEntryView modally

## Workout detail

- [x] Render workout date as title using human-friendly format
- [x] Render basic exercises lists - title and skipped toggle
- [x] Render exercises with edit controls
- [x] Add notes box
- [x] Add delete and save buttons
- [x] Implement delete and save functionality
- [x] Prevent cascaded workout deletion from crashing retained views
- [x] Move Delete into an overflow menu beside Save in Edit mode
- [x] Factor out the exercise row into a private view
- [x] Show each exercise in a separate card
- [x] Add a Focus badge to the focused exercise card
- [x] Show target weight and reps for the focused exercise
- [x] Add custom toggle UI for skipped and progress
- [x] Show a right-aligned Progress on next workout control for new/latest focused exercise entries and hint text when set to no
- [x] Show hint text when an exercise is skipped
- [x] Add consistent row heights and aligned stepper controls for weights and reps
- [x] Present Workout Detail modally and allow dismissing unsaved changes without confirmation
