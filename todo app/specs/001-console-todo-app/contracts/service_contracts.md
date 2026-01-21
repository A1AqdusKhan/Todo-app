# Service Contracts: Todo Application

**Date**: 2026-01-09
**Status**: Draft

## Summary

This document defines the public interface for the `TodoService`. This service encapsulates the core business logic of the application and is called by the presentation layer (Console UI). The contracts are represented as Python function signatures.

---

## Service: `TodoService`

### Dependencies

-   An implementation of the `InMemoryRepository`.

### Methods

#### `add_task(description: str) -> Task`

Adds a new task to the repository.

-   **Parameters**:
    -   `description`: The text for the new task.
-   **Returns**: The newly created `Task` object, including its generated ID.
-   **Errors**: Raises `ValueError` if the description is empty.

---

#### `get_all_tasks() -> list[Task]`

Retrieves all tasks from the repository.

-   **Parameters**: None.
-   **Returns**: A list of all `Task` objects. Returns an empty list if no tasks exist.

---

#### `get_task_by_id(task_id: int) -> Task | None`

Retrieves a single task by its unique identifier.

-   **Parameters**:
    -   `task_id`: The ID of the task to retrieve.
-   **Returns**: The `Task` object if found, otherwise `None`.

---

#### `update_task(task_id: int, new_description: str) -> Task`

Updates the description of an existing task.

-   **Parameters**:
    -   `task_id`: The ID of the task to update.
    -   `new_description`: The new description text.
-   **Returns**: The updated `Task` object.
-   **Errors**:
    -   Raises `ValueError` if the `new_description` is empty.
    -   Raises `KeyError` if no task with the given `task_id` exists.

---

#### `mark_task_complete(task_id: int) -> Task`

Marks an existing task as complete.

-   **Parameters**:
    -   `task_id`: The ID of the task to complete.
-   **Returns**: The updated `Task` object with `is_complete` set to `True`.
-   **Errors**: Raises `KeyError` if no task with the given `task_id` exists.

---

#### `delete_task(task_id: int) -> bool`

Deletes a task from the repository.

-   **Parameters**:
    -   `task_id`: The ID of the task to delete.
-   **Returns**: `True` if the deletion was successful, `False` otherwise (e.g., if the task did not exist).
