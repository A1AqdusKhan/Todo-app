# Quickstart: In-Memory Python Console-Based Todo Application

**Date**: 2026-01-09
**Status**: Draft

## Overview

This guide provides instructions on how to set up and run the Todo application on a local machine.

## Prerequisites

-   Python 3.11 or higher.

## Setup Instructions

1.  **Clone the Repository**:
    *(Assuming the project is under version control. If not, simply navigate to the project directory.)*

    ```bash
    git clone <repository-url>
    cd <project-directory>
    ```

2.  **Create and Activate a Virtual Environment**:
    It is highly recommended to use a virtual environment to manage project dependencies.

    *On macOS / Linux:*
    ```bash
    python3 -m venv .venv
    source .venv/bin/activate
    ```

    *On Windows:*
    ```powershell
    python -m venv .venv
    .\.venv\Scripts\Activate.ps1
    ```

3.  **Install Dependencies**:
    *(This project currently has no external dependencies, but this step is included for future-proofing.)*

    ```bash
    pip install -r requirements.txt
    ```
    *(Note: A `requirements.txt` file will be created once dependencies are added.)*

## How to Run the Application

Once the setup is complete, you can start the application by running the main script from the root of the project directory:

```bash
python src/main.py
```

The application will launch, and you will see the main menu printed to the console. You can then interact with the application by entering the number corresponding to the desired menu option.

## Expected Output

```
Todo Application
================
Menu:
1. Add a new task
2. View all tasks
3. Mark a task as complete
4. Update a task
5. Delete a task
6. Exit
Enter your choice:
```
