
![CI](https://github.com/Cody215/SQL-Database-Agent/.github/workflows/ci.yml/badge.svg)


# Natural Language SQL Agent

A Python application that transforms messy employee CSV data into a normalized relational database and lets users query it using natural language. It combines a data-cleaning pipeline, SQLAlchemy schema management, a LangChain-powered SQL agent and a Streamlit chat interface.

Project status: ETL pipeline, database schema, SQL agent and Streamlit UI are implemented. The automated test suite covers the data pipeline, database safety, agent orchestration and UI flow. Real Gemini API evaluation is available as a separate test but has not yet been completed.

Key features

- Data processing: Cleans and validates raw CSV data before loading it into a relational database.

- Database design: Organizes employee data into normalized tables with relationships and foreign keys.

- Natural-language queries: Converts plain-English questions into SQL and returns database results.

- Query safety: Restricts agent execution to read-only queries, with both application-level and database-level safeguards.

- Error recovery: Uses a retry loop to handle SQL generation and execution errors.

- Testing and CI: Includes automated tests and a GitHub Actions workflow.

Tech stack: Python, LangChain, Gemini, SQLAlchemy, pandas, SQLite, PostgreSQL, Streamlit, pytest, GitHub Actions.

## Problem

Business data is often stored in inconsistent CSV files, while extracting useful insights typically requires SQL knowledge. This project explores an end-to-end solution: cleaning and organizing raw data, then allowing users to retrieve information through natural-language questions.

It also addresses query reliability by combining schema-aware SQL generation, error recovery and read-only database safeguards.

## Architecture

The application has two main workflows: data preparation and natural-language querying.

```mermaid
flowchart TD
    A[Raw Employee CSV] --> B[Python ETL Pipeline]
    B --> C[Data Cleaning and Validation]
    C --> D[Normalized SQLite Database]

    E[User] --> F[Streamlit UI / CLI]
    F --> G[LangChain SQL Agent]
    H[Database Schema Context] --> G
    G --> I[SQL Generation and Validation]
    I --> J[Read-Only Database Connection]
    J --> D
    D --> K[Query Results]
    K --> F
    F --> E
```

**Data preparation:** The ETL pipeline extracts employee data from CSV, applies documented cleaning and validation rules, and loads the results into a normalized SQLite database.

**Natural-language querying:** Users submit questions through the Streamlit interface or CLI. The agent uses database schema context to generate SQL, validates the query, executes it through a read-only connection, and returns the results.

**Database migration:** SQLAlchemy supports the planned PostgreSQL migration without requiring changes to the core schema definitions.

## Project Structure

```text
employee-sql-agent/
├── data/
│   ├── raw/
│   └── processed/
├── .github/
│   └── workflows/
│       └── ci.yml
├── sql/
│   ├── 01_schema.sql
│   └── 02_roles.sql
├── src/
│   ├── clean.py
│   ├── schema.py
│   ├── schema_metadata.py
│   ├── pipeline.py
│   ├── agent.py
│   └── db.py
├── tests/
│   ├── test_clean.py
│   ├── test_schema_metadata.py
│   ├── test_agent.py
│   ├── test_app.py
│   └── eval_questions.py
├── main.py
├── ask.py
├── app.py
├── .env.example
└── requirements.txt
```

| Directory / File | Purpose |
|---|---|
| `src/` | Data cleaning, database schema, pipeline and SQL agent implementation |
| `tests/` | Unit, integration, agent and UI tests |
| `sql/` | Database schema reference and PostgreSQL role definitions |
| `.github/workflows/` | GitHub Actions CI configuration |
| `main.py` | ETL pipeline entry point |
| `ask.py` | Command-line interface for natural-language queries |
| `app.py` | Streamlit user interface |
| `data/` | Raw source data and generated database files |

## Setup and Installation

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Configure environment variables

Copy the example environment file:

```bash
cp .env.example .env
```

The default `ETL_DATABASE_URL` uses SQLite, so no separate database server is required for local development.

To use the natural-language SQL agent, add your Gemini API key to `.env`:

```env
GOOGLE_API_KEY=your_api_key
```

Get an API key from [Google AI Studio](https://aistudio.google.com/apikey).

### 3. Prepare the database

Run the ETL pipeline:

```bash
python main.py
```

This processes the source CSV, applies the data-cleaning rules and creates the SQLite database.

### 4. Run the application

**Streamlit interface:**

```bash
streamlit run app.py
```

**Command-line interface:**

```bash
python ask.py
```

You can also pass a question directly:

```bash
python ask.py "How many active employees work remotely?"
```

### 5. Run the tests

```bash
pytest tests/ -v
```

The automated test suite does not require a Gemini API key. Real-model evaluation is run separately:

```bash
python -m tests.eval_questions
```

## Data Pipeline and Cleaning

The ETL pipeline processes an employee dataset containing 1,020 rows and 12 columns. It applies explicit cleaning and validation rules before loading the data into the database.

| Data issue | Cleaning approach |
|---|---|
| Department and region combined in one column | Split into separate fields and normalized into dimension tables |
| Missing or implausible ages | Convert to nullable integers; values outside 16–80 become NULL |
| Missing or negative salaries | Convert invalid values to NULL rather than inventing replacements |
| Inconsistent phone numbers | Remove sign artifacts and format valid 10-digit numbers |
| Dates stored as text | Parse into date values |
| Inconsistent status and performance labels | Normalize casing and replace unrecognized values with NULL |

The pipeline also generates a before-and-after data quality report, showing which values were cleaned and which were treated as invalid.

## Database Design

The employee dataset is organized into a normalized relational schema:

- **employees:** Main employee records, linked through foreign keys.
- **departments:** Department information.
- **regions:** Regional information.
- **performance_levels:** Performance labels and their numeric rankings.

The `performance_levels.rank` field provides a consistent way to compare performance categories without relying on string comparisons.

SQLAlchemy Core defines the database schema, allowing the same table definitions to be used with SQLite and a future PostgreSQL migration.

## SQL Agent Design

The natural-language SQL agent uses LangChain and Gemini to interpret questions, generate SQL queries and retrieve database results.

Its implementation includes:

- **Schema-aware generation:** Uses database introspection and curated metadata to provide table relationships, column types and valid values to the LLM.
- **Query execution:** Executes generated SQL against the connected database.
- **Error recovery:** Sends execution errors back to the LLM to generate a corrected query, with a retry limit.
- **Query validation:** Checks generated statements to restrict execution to SELECT queries.

### Read-Only Database Safeguards

The agent uses a separate `AGENT_DATABASE_URL` rather than the ETL database connection.

For SQLite, the agent opens the database in read-only mode. A destructive query was tested and rejected by the database connection.

The application also checks generated SQL before execution, providing a second layer of protection.

A PostgreSQL read-only role and permission configuration are included in `sql/02_roles.sql` for the planned PostgreSQL migration. This configuration has not yet been deployed.

## Streamlit Interface

The Streamlit application provides a chat-based interface for asking questions about the employee dataset.

Key features include:

- Natural-language question input.
- Example questions to help users get started.
- Display of query results.
- Expandable explanations showing the generated SQL and any correction attempts.

The interface calls the same `ask()` function as the command-line application, keeping the query logic shared between both entry points.

Schema context is also reused within a session to avoid repeatedly introspecting the database for every question.

## Testing and Continuous Integration

The project includes automated tests covering data cleaning, database schema metadata, agent behaviour and the Streamlit interface.

| Test area | Coverage |
|---|---|
| Data cleaning | Validation of cleaning and transformation rules |
| Schema metadata | Database introspection and schema context generation |
| SQL agent | Retry handling, query safety and malformed output |
| Streamlit UI | Application flow using Streamlit AppTest |

GitHub Actions runs the ETL pipeline and automated test suite on every push and pull request.

The agent tests use a scripted fake LLM, allowing the orchestration and safety logic to be tested without API calls.

### Real-Model Evaluation

A separate evaluation script, `tests/eval_questions.py`, contains six questions with expected answers calculated from the source dataset.

It requires a Gemini API key and makes real API calls, so it is excluded from the automated CI suite.

The real-model evaluation has not yet been completed. Run it locally with:

```bash
python -m tests.eval_questions
```

This helps assess whether the model generates correct SQL for questions against the actual database, beyond what scripted tests can verify.

## Future Improvements

- Complete real Gemini API evaluation and refine schema metadata based on the results.
- Migrate the database to PostgreSQL and apply database-level read-only permissions.
- Expand the evaluation dataset with more complex questions and expected SQL results.
