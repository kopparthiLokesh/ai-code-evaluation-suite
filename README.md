# AI Code Evaluation Suite

<img width="1895" height="860" alt="Screenshot (1064)" src="https://github.com/user-attachments/assets/4b9078c1-8a98-430a-8160-d6b31b75ddcd" />


A web-based platform for evaluating Python code submissions against visible and hidden test cases. The project demonstrates automated code evaluation, test-driven problem solving, and structured evaluation results through a web interface.

## Overview

AI Code Evaluation Suite provides coding challenges where users submit Python solutions and receive evaluation results. The evaluator runs the submitted code against test cases and reports whether the solution passes.

The project is designed as a local demonstration of an automated code-evaluation workflow.

## Features

- **Python coding challenges** with starter code and task instructions
- **Visible and hidden test cases** for checking solution behavior
- **Automated evaluation** with pass/fail results
- **Evaluation reports** showing test outcomes
- **Web-based interface** for selecting challenges, editing submissions, and running evaluations
- **Docker Compose setup** for running the application locally

## Technology Stack

- Python
- FastAPI
- Next.js
- Docker
- Docker Compose

## Project Challenges

The application includes five coding challenges:

1. Collect Paginated API Results
2. Deduplicate Records
3. Palindrome Normalization
4. Retry with Exponential Backoff
5. Transform Nested API Users

Each challenge includes a problem contract and an evaluation workflow.

## Getting Started

### Prerequisites

- Docker Desktop
- Docker Compose
- Git

### Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/BuddyDew/ai-code-evaluation-suite.git
   ```

2. Open the project directory:

   ```bash
   cd ai-code-evaluation-suite
   ```

3. Start the application:

   ```bash
   docker compose up --build
   ```

4. Open the application in your browser:

   - Web application: http://localhost:3000
   - API documentation: http://localhost:8000/docs

Keep the terminal running while you use the application.

### Stop the Application

Press `Ctrl+C` in the terminal running Docker Compose, then execute:

```bash
docker compose down
```

## How to Use

1. Open the web application.
2. Select a coding challenge from the challenge list.
3. Read the task requirements and starter code.
4. Implement your solution in the code editor.
5. Select **Run Evaluation**.
6. Review the evaluation report and test results.
7. Repeat with other challenges.

## Testing and Verification

The application was launched locally using Docker Compose. All five included challenges were tested, and the solutions used during testing passed the displayed evaluations, including their hidden test cases.

Passing the available tests demonstrates correctness for those test cases; it does not guarantee that a solution is correct for every possible input.

## Limitations

- The current challenge set focuses on Python.
- Evaluation results depend on the test cases provided by the project.
- Passing tests does not prove that a solution is free of all bugs.
- The project is intended for local demonstration and learning, not as a publicly exposed service for running untrusted code.

## Future Improvements

Potential extensions include:

- Additional coding challenges and difficulty levels
- More detailed runtime and resource-usage reporting
- Expanded debugging and code-review feedback
- Support for additional programming languages
- Persistent evaluation history and analytics

## Acknowledgements

This project is based on the [AI Code Evaluation Suite](https://github.com/kopparthiLokesh) repository.

## License

Refer to the repository’s `LICENSE` file for license terms.
