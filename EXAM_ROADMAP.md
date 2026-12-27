# Examination TODO Roadmap

Use this file as a quick navigation guide during the exam.

## Q1 – Compose task list (20 points)
**File:** `ui/TaskScreen.kt`

Find `TODO Q1`.
- Render `uiState.tasks` using `LazyColumn`.
- Reuse the supplied `TaskItem` composable.
- Display each task's title, description, and completion checkbox through `TaskItem`.

## Q2 – User interaction (25 points)
**File:** `ui/TaskScreen.kt`

Find `TODO Q2`.
- Read and validate the entered title.
- Call `viewModel.addTask(...)`.
- Clear the input after a valid add.
- Connect each task checkbox to `viewModel.updateTaskCompletion(...)`.

## Q3 – ViewModel and repository operations (25 points)
**Files:** `data/TaskRepository.kt`, `viewmodel/TaskViewModel.kt`

Find `TODO Q3` in both files.
- Add a task to the in-memory collection.
- Update the completion status of the selected task.
- Call repository operations from the ViewModel using `viewModelScope`.
- Keep repository access out of composable functions.

## Q4 – Coroutines and Flow (20 points)
**Files:** `data/TaskRepository.kt`, `viewmodel/TaskViewModel.kt`

Find `TODO Q4` in both files.
- Expose the repository's task stream as `Flow<List<Task>>`.
- Collect the stream in the ViewModel using a coroutine.
- Update the UI state when a new list is emitted.
- Set the loading state to false after the first data emission.

## Q5 – UI states (10 points)
**File:** `ui/TaskScreen.kt`

Find `TODO Q5`.
- Show a loading indicator while `uiState.isLoading` is true.
- Show an empty-state message if loading has finished and there are no tasks.
- Show the task list when tasks are available.

## Supplied files – do not spend exam time rewriting these
- `data/Task.kt`
- `ui/TaskItem.kt`
- `viewmodel/TaskUiState.kt`
- `MainActivity.kt`
- `ui/theme/Theme.kt`
- Gradle configuration and dependencies
