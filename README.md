# consensus-matrix

A comprehensive framework designed for coordinating complex protocol execution, enforcing state validation, and establishing consensus methodologies through automated gating systems.

consensus-matrix acts as the orchestration layer for multidisciplinary operations, linking motion protocols, database state, external tooling, automated generation, and complex voting strategies, ensuring that operational sequences adhere to defined criteria before execution.

## ✨ Features

*   **Automated State Validation:** Implements automated gating systems to halt or modify execution based on predefined state criteria.
*   **Consensus Mechanism:** Utilizes dedicated methods (`consensus_voter.py`) for ensuring agreement among various calculated states and operations.
*   **Protocol Management:** Defines clear structures for handling specific communication methods, including motion protocols (`motion_protocol.py`) and protocol framing.
*   **System Monitoring:** Features state watchers (`schema_watcher.py`) to monitor database or schema integrity in real-time.
*   **Operational Automation:** Integrates tools for remote execution (headless shell simulation), data extraction, and external communication (Mastodon engagement).
*   **Engine Integration:** Includes components for handling operational logic engines (`ax_engine.py`) that bind observed states to executing protocols.
*   **Configuration and Reporting:** Utilizes Terraform structures for infrastructure definition and schema management (`database_schema_editor.py`).
*   **Test Driven Approach:** Extensive unit and integration testing (`tests/`) covering business logic, state transitions, and audit checks.

## ⚙️ Architecture Overview

The Consensus Matrix framework is structured around several core services and components coordinated through a central protocol execution flow.

1.  **Protocol Layer (`motion_protocol.py`, `protocol_frame.py`):** Defines the format and rules governing interactions and state transitions.
2.  **State and Schema Layer (`schema_watcher.py`, `database_schema_editor.py`):** Manages the persistence of system status and validates adherence to structural requirements.
3.  **Execution Layer (`ax_engine.py`, `run_gates.py`):** Orchestrates the actual execution flow, checking gates before allowing operations to proceed and managing consensus voting.
4.  **Integration Layer (`src/*.py` modules):** Interacts with external systems, configurations, and environment tooling (e.g., `docker_runner.py`, `extract_headless_shell.py`, `openai_config.py`).
5.  **Control Layer (`consensus_voter.py`):** Implements the voting logic used to achieve consensus for complex protocol completions.

## 🚀 Setup Instructions

### Prerequisites

*   Python 3.x
*   Docker installed
*   Terraform (for infrastructure reporting)

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/brzdev8/consensus-matrix.git
    cd consensus-matrix
    ```

2.  Install dependencies (ensure you use the appropriate virtual environment):
    ```bash
    # Assuming management via a requirements file (if present, otherwise install directly)
    pip install -r requirements.txt
    ```

### Configuration

Detailed setup of project configuration, infrastructure definitions, and environment variables is handled via files like `variables.tf` and `src/openai_config.py`. Refer to the provided documentation for detailed environmental setup necessary to run complex consensus trials.

## 🧪 Testing & Validation

The quality and robustness of the workflow are ensured through comprehensive testing integrated into the repository:

*   **Workflow Tests:** Validates the entire execution sequence, focusing on state changes and flow control. (`tests/conversation_flow_tests.py`)
*   **Collision Testing:** Verifies the system's resilience and state handling under collision scenarios. (`tests/test_state_collision.py`)
*   **Audit Checks:** Focuses on validating the integrity and correctness of transaction logs and security boundaries. (`tests/test_audit_logic.py`)
*   **Business Rule Testing:** Exercises the core criteria used by the gating and consensus logic. (`tests/rubric_digest.py`)