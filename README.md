# axiom-forge

A powerful framework for project orchestration and workflow management involving system calls, topology mapping, PostgreSQL interaction, and comprehensive command-line testing.

## Table of Contents

*   [Features](#features)
*   [Installation](#installation)
*   [Usage](#usage)
*   [Core Architecture](#core-architecture)

## Features

**Project Orchestration:** Facilitate complex workflows and manage the state of projects through dedicated services and modules.

**System Interaction:** Leverage integrated functions for making system calls and monitoring devices within the workflow.

**Topology Mapping:** Provide capabilities for mapping and managing system topology, crucial for state analysis and orchestration planning.

**PostgreSQL Integration:** Seamlessly interact with PostgreSQL databases for persistent data storage, relation extraction, and error handling.

**Comprehensive Testing Suite:** Includes extensive unit and integration tests designed to ensure the reliability and correctness of the workflows and modules.

**Command-Line Interface (CLI):** Provide powerful command-line tools for executing tasks, managing projects, and issuing configuration changes.

## Installation

### Prerequisites

Ensure you have the following installed on your system:

*   **Go:** Required for compiling and running the backend framework.
*   **Docker:** Required to build and run the dependency containers for development and deployment.
*   **PostgreSQL:** Required for database operations (configured according to `faz.yaml` or system defaults).

### Setup

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/hsignet927/axiom-forge.git
    cd axiom-forge
    ```

2.  **Build the application:**
    Build the main Go binary.
    ```bash
    go build -o axiom-forge .
    ```

3.  **Configuration:**
    Review and configure external files, such as `test_scenario.yaml` and `faz.yaml`, to define the project workflows, system devices, and database connections.

4.  **Run Tests:**
    Execute the comprehensive testing suite:
    ```bash
    go test ./...
    ```

5.  **Run Docker (Optional):**
    Use the provided `Dockerfile` to manage the application environment or services related to the framework.

## Usage

`axiom-forge` is designed to be a backbone for complex workflows. The core operations focus on managing dependencies, mapping system states, persisting data, and executing specific commands.

### Orchestrating Workflows

Workflows are defined via YAML configuration files (e.g., `test_scenario.yaml`). These files dictate the sequence of actions involving:
*   Executing system calls (`src/utils/unix_syscalls.go`).
*   Obtaining system topology (`src/core/topology.go`).
*   Interacting with persisted data in PostgreSQL (`src/db/`).

### Database Interaction

The framework handles the secure extraction, acknowledgment, and robust error handling when interacting with PostgreSQL relations. Use modules like `src/db/pg_error_handler.go` to manage database errors gracefully during workflow execution.

### CLI Access

The command-line interface, managed by utilities within `src/utils/`, allows users to script complex interactions, automate system checks, and manage core project commands via `src/issues_command.go` and other dedicated commands.

## Core Architecture

The framework is structured around several core functional areas:

*   **`src/core`:** Contains the fundamental logic for application state and data management, including topology management (`topology.go`), metadata handling (`metadata.go`), and service coordination (`project_service_handler.go`).
*   **`src/db`:** Houses the specialized persistence layer responsible for PostgreSQL interactions, including relation extraction and error management.
*   **`src/utils`:** Provides utility functions for system interactions (`unix_syscalls.go`), monitoring (`monitor.go`), and command execution (`stats_cmd.go`).
*   **Testing Infrastructure:** A robust set of tests (`*test.go` files) ensures that the orchestrating logic, database interactions, and core functions are highly reliable across diverse scenarios, including mocked PostgreSQL interactions and simulated system calls.