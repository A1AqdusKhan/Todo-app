# In-Memory Python Console-Based Todo Application Implementation Tasks

**Version**: 1.0 (Generated from Spec and Plan)
**Date**: 2026-01-20

## Overview

This task breakdown details the steps to build the In-Memory Python Console-Based Todo Application as specified in `spec.md` and designed in `plan.md`. It follows a clean architecture approach, starting with core infrastructure and layering up to the user interface.

**Estimated Timeline**: To be determined (Phase I focus on correctness, clarity, and process)
**Team Size**: Individual developer (agentic development)

---

## Phase 1: Core Infrastructure

**Timeline**: (Initial Setup)
**Dependencies**: None

### Task 1.1: Project Setup
- [x] Create `src/` directory.
- [x] Create subdirectories: `src/models/`, `src/services/`, `src/repositories/`, `src/presentation/`.
- [x] Create `main.py` in `src/`.
- [x] Create `tests/` directory (for future test phases).

### Task 1.2: Basic Configuration
- [x] Ensure Python 3.11 environment is available.
- [x] No external dependencies, so no `requirements.txt` initially.

### Task 1.3: Basic Logging
- [x] Implement simple console logging for informational messages and errors.

---

## Phase 2: Data Layer

**Timeline**: (Layer 1)
**Dependencies**: Phase 1 complete

### Task 2.1: Task Model Definition
- [ ] Create `src/models/task.py`.
- [ ] Define `Task` class with attributes: `id` (unique identifier, e.g., integer), `description` (string), `is_complete` (boolean, default False).

### Task 2.2: In-Memory Repository Implementation
- [ ] Create `src/repositories/in_memory_repository.py`.
- [ ] Define `InMemoryRepository` class to manage `Task` objects.
- [ ] Implement methods:
    - [ ] `add(task: Task) -> Task`
    - [ ] `get_all() -> List[Task]`
    - [ ] `get_by_id(task_id: int) -> Optional[Task]`
    - [ ] `update(task: Task) -> Task` (Updates an existing task by ID)
    - [ ] `delete(task_id: int) -> bool`

---

## Phase 3: Business Logic Layer

**Timeline**: (Layer 2)
**Dependencies**: Phase 2 complete

### Task 3.1: Todo Service Implementation
- [ ] Create `src/services/todo_service.py`.
- [ ] Define `TodoService` class, injecting `InMemoryRepository`.
- [ ] Implement methods based on `spec.md` user stories and functional requirements:
    - [ ] `add_task(description: str) -> Task` (FR-001)
    - [ ] `get_all_tasks() -> List[Task]` (FR-002)
    - [ ] `mark_task_complete(task_id: int) -> Optional[Task]` (FR-005)
    - [ ] `update_task_description(task_id: int, new_description: str) -> Optional[Task]` (FR-003)
    - [ ] `delete_task(task_id: int) -> bool` (FR-004)

---

## Phase 4: API/Interface Layer

**Timeline**: (Layer 3)
**Dependencies**: Phase 3 complete

### Task 4.1: Console UI Implementation
- [ ] Create `src/presentation/console_ui.py`.
- [ ] Define `ConsoleUI` class, injecting `TodoService`.
- [ ] Implement methods for user interaction:
    - [ ] Display main menu (Add, View, Update, Delete, Complete, Exit).
    - [ ] Get user input for menu choices.
    - [ ] Prompt for task details (description, ID).
    - [ ] Format and display task lists (including completion status).
    - [ ] Display error messages for invalid input or task not found.

### Task 4.2: Main Application Loop
- [ ] Implement application entry point in `src/main.py`.
- [ ] Initialize `InMemoryRepository`, `TodoService`, and `ConsoleUI`.
- [ ] Create main loop to present menu and handle user choices, delegating to `ConsoleUI` and `TodoService`.
- [ ] Handle application exit.

---

## Phase 5: Cross-Cutting Concerns

**Timeline**: (Refinement)
**Dependencies**: Phases 3 & 4 (for specific error scenarios)

### Task 5.1: Error Handling for Task Operations
- [ ] Implement error messages for "Task not found" (e.g., for Update, Delete, Mark Complete with invalid ID).
- [ ] Implement error message for "Empty description" when adding/updating a task.
- [ ] Handle cases where user input for IDs is non-numeric.

### Task 5.2: Input Validation for Menu Choices
- [ ] Validate user's main menu choice to ensure it's a valid option.
- [ ] Display "Invalid option" message for unexpected input.

---

## Phase 6: Testing & Quality (Future Phases)

**Timeline**: (To be determined for Phase II)
**Dependencies**: All implementation phases complete

### Task 6.1: Unit Tests (Placeholder)
- [ ] Write unit tests for `Task` model.
- [ ] Write unit tests for `InMemoryRepository` methods.
- [ ] Write unit tests for `TodoService` business logic.

### Task 6.2: Integration Tests (Placeholder)
- [ ] Write integration tests for `ConsoleUI` interaction with `TodoService`.
- [ ] Write end-to-end tests for critical user journeys (add, view, complete, delete).
