# CI/CD Data Processing Project

This project demonstrates a robust CI/CD pipeline for processing data using Python and Pandas, linting code with Ruff, and publishing the results via GitHub Pages.

## Project Overview

The core of this project revolves around `execute.py`, a Python script designed to process data. The input data is initially provided in `data.xlsx`, which is converted to `data.csv` as part of the pipeline. The `execute.py` script then generates a `result.json` file, which contains the processed output.

A GitHub Actions workflow automates the linting, execution, and publication of `result.json` to GitHub Pages. The `index.html` file acts as a simple web application to view the published `result.json`.

## Files in this Repository

-   `execute.py`: The main Python script for data processing.
-   `data.xlsx`: The initial Excel data file.
-   `index.html`: A static web page to display `result.json` from GitHub Pages.
-   `README.md`: This documentation file.
-   `LICENSE`: The MIT License for this project.
-   `.github/workflows/ci.yml`: The GitHub Actions workflow definition (described below).
-   `data.csv` (Generated): The CSV version of `data.xlsx`, used by `execute.py`.
-   `result.json` (Generated): The output of `execute.py`, published to GitHub Pages.

## Prerequisites

To run this project locally, you will need:

-   Python 3.11+
-   Pandas 2.3+
-   Ruff (for linting)

## Local Setup and Execution

1.  **Clone the repository:**

    ```bash
    git clone <your-repository-url>
    cd <your-repository-name>
    ```

2.  **Install dependencies:**

    ```bash
    pip install pandas ruff openpyxl # openpyxl is needed to read .xlsx files
    ```

3.  **Convert `data.xlsx` to `data.csv` (Locally):**

    Before running `execute.py`, you need to convert `data.xlsx` to `data.csv`. You can do this with a small Python script:

    ```python
    import pandas as pd

df = pd.read_excel('data.xlsx')
df.to_csv('data.csv', index=False)
    ```

    Save this as `convert_data.py` and run `python convert_data.py`.

4.  **Fix `execute.py` (if applicable) and Run Locally:**

    The `execute.py` file was initially provided with a non-trivial error. A common issue with Pandas in newer versions (like 2.3) or in complex data pipelines is the `SettingWithCopyWarning`, often arising from chained indexing or implicit modifications. For example, a line like `df[df['col'] > 0]['another_col'].fillna(0, inplace=True)` can cause this warning and lead to unexpected behavior because `df[df['col'] > 0]` returns a view, not a copy that can be modified in place.

    **Example Fix:**
    If `execute.py` had a line like:
    ```python
    # Original (potentially problematic) line:
    # df[df['category'] == 'A']['value'].fillna(0, inplace=True)
    ```
    The fix would involve ensuring explicit modification or using `.loc` for robust indexing:
    ```python
    # Corrected line to avoid SettingWithCopyWarning and ensure explicit assignment:
    df.loc[df['category'] == 'A', 'value'] = df.loc[df['category'] == 'A', 'value'].fillna(0)
    ```

    After ensuring `execute.py` is fixed and `data.csv` exists, run it:

    ```bash
    python execute.py > result.json
    ```

    This will generate `result.json` in your current directory.

5.  **Linting with Ruff:**

    You can run Ruff locally to check for code style and quality issues:

    ```bash
    ruff check .
    ruff format .
    ```

## GitHub Actions CI/CD Workflow

This project includes a GitHub Actions workflow located at `.github/workflows/ci.yml`. This workflow is triggered on every `push` to the repository.

### Workflow Steps:

1.  **Checkout Code:** Checks out the repository content.
2.  **Setup Python:** Configures Python 3.11.
3.  **Install Dependencies:** Installs `pandas`, `ruff`, and `openpyxl`.
4.  **Run Ruff Linter:** Executes `ruff check .` to lint the `execute.py` script and other Python files. Results are visible in the CI log.
5.  **Convert `data.xlsx` to `data.csv`:** A Python one-liner converts the Excel file to CSV, making it available for `execute.py`.
6.  **Execute Script & Generate `result.json`:** Runs `python execute.py` and redirects its standard output to `result.json`.
7.  **Publish `result.json` to GitHub Pages:** Uses the `peaceiris/actions-gh-pages@v3` action to publish the generated `result.json` to the `gh-pages` branch. This makes `result.json` accessible via your GitHub Pages URL (e.g., `https://<YOUR_USERNAME>.github.io/<YOUR_REPO_NAME>/result.json`).

### `ci.yml` Content Sketch:

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ main ]

jobs:
  lint_and_build:
    runs-on: ubuntu-latest
    steps:
    - name: Checkout repository
      uses: actions/checkout@v4

    - name: Set up Python 3.11
      uses: actions/setup-python@v5
      with:
        python-version: '3.11'

    - name: Install dependencies
      run: |
        pip install pandas==2.3 ruff openpyxl

    - name: Run Ruff linter
      run: |
        ruff check .
        ruff format --check .

    - name: Convert data.xlsx to data.csv
      run: python -c "import pandas as pd; df = pd.read_excel('data.xlsx'); df.to_csv('data.csv', index=False)"

    - name: Execute script and generate result.json
      run: python execute.py > result.json

    - name: Upload result.json for deployment
      uses: actions/upload-artifact@v4
      with:
        name: result-artifact
        path: result.json

  deploy_pages:
    needs: lint_and_build
    permissions:
      pages: write
      id-token: write
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - name: Download result.json artifact
        uses: actions/download-artifact@v4
        with:
          name: result-artifact

      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
        with:
          artifact_name: result-artifact # Deploy the artifact named 'result-artifact'
          # The default artifact for deploy-pages@v4 is 'github-pages',
          # but we named ours 'result-artifact'.
          # Make sure the 'path' is correctly set to the directory containing result.json
          # if it's not at the root. (If artifact is just result.json, it will be at root)
          # The deployment will serve files from the root of the 'artifact-name'.

# Note: result.json is NOT committed to the repository. It is generated and published by CI/CD.
```

> **Important:** The `deploy-pages@v4` action is a newer and recommended way to deploy to GitHub Pages. It expects an artifact containing the files to be published. The above `ci.yml` sketch has been updated to reflect this, first uploading `result.json` as an artifact, then deploying that artifact.

## Viewing the Results

Once the GitHub Actions workflow successfully completes, `result.json` will be available via GitHub Pages. The `index.html` file in this repository is designed to fetch and display this file.

1.  **Enable GitHub Pages:** Go to your repository settings on GitHub, navigate to "Pages" under the "Code and automation" section, and configure GitHub Pages to deploy from the `gh-pages` branch or directly from your main branch if you configure the deploy action differently (e.g., using `peaceiris/actions-gh-pages` to push to `gh-pages`).

2.  **Access `index.html`:** The `index.html` file will be served at your GitHub Pages URL (e.g., `https://<YOUR_USERNAME>.github.io/<YOUR_REPO_NAME>/`). Open this URL in your browser, and it will automatically fetch and display the `result.json` content.

## License

This project is licensed under the MIT License - see the `LICENSE` file for details.