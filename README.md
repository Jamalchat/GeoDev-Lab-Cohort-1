# Week 3
## 🛠️ Step-by-Step Data Preparation Procedure (QGIS)

### Step 1: Coordinate Reference System (CRS) Verification &amp; Reprojection

1. Open QGIS and load the raw **Delta State LGAs** polygon boundary layer and any secondary layers (e.g., national settlement extents or road networks).
2. Verify the native CRS under `Layer Properties &gt; Information`[3]. The raw layers were defined in **EPSG:4326 (WGS 84)**, which uses angular units (degrees) that are unsuitable for distance or area calculations[3].
3. **Reproject the layer**:
  * Open the **Processing Toolbox** (`Processing &gt; Toolbox`).
  * Navigate to `Vector general &gt; Reproject layer`.
  * Set **Target CRS** to **EPSG:32631 (WGS 84 / UTM Zone 31N)** (or **EPSG:32632**, depending on your specific LGA focus across Delta State).
  * *Note*: Do **not** use `Properties &gt; Source &gt; Assign CRS`, as assigning merely relabels the metadata without recalculating coordinate values.

### Step 2: Running the 5 Data Quality Checks

Before performing spatial operations, run the five standard quality checks on the dataset:

1. **CRS Verification**: Confirm that the target layer displays as a projected system (`UTM Zone 31N`, meters).
2. **Missing/Null Values**: Open the **Attribute Table** and check required fields for `NULL` or missing records.
3. **Duplicate Features**: Check for duplicated LGA entries or overlapping spatial features.
4. **Geometry Validity**: Check vector geometries for self-crossing polygons or invalid ring structures.
5. **Coverage Completeness**: Verify that all 25 LGAs of Delta State are completely covered and no spatial extents cut off prematurely.

### Step 3: Layer Alignment &amp; Clipping

1. Ensure both the overlay boundary (Delta State LGAs) and the input layer (e.g., national settlements or infrastructure) share the same Projected CRS (**EPSG:32631**) before clipping.
2. Open the **Clip tool** via `Processing &gt; Toolbox &gt; Vector overlay &gt; Clip`.
3. Set:
  * **Input layer**: The larger contextual dataset (e.g., national settlement extent).
  * **Overlay layer**: The reprojected Delta State LGAs boundary layer.
4. Run the tool to trim all external data outside Delta State.

### Step 4: Exporting Analysis-Ready GeoPackage

1. Save the clipped output directly to a **GeoPackage (** **.gpkg** **)** container rather than a Shapefile.
2. Name the output file clearly: `delta_state_analysis_ready.gpkg`.
3. Save the file in the `data/processed/` directory of your repository.

---

## 📝 Data Preparation Note &amp; Quality Report

### 1\. Selected CRS and Justification

* **Chosen CRS**: `EPSG:32631 (WGS 84 / UTM Zone 31N)`.
* **Justification**: Delta State lies in South-Western/Southern Nigeria (\~5°E to 6°45'E). Geographic systems (EPSG:4326) store coordinates in angular degrees, making area and distance measurements inaccurate[3]. UTM Zone 31N projects the surface into linear units (meters), making it suitable for accurate spatial analysis across Western and South-Western Nigeria.

### 2\. Operations Performed

* **Reprojected**: Delta State LGA boundary layer and national contextual layer from `EPSG:4326` to `EPSG:32631`.
* **Clipped**: National settlement extent dataset clipped strictly down to the Delta State LGA boundary, removing unnecessary features outside the study area to optimize performance.

### 3\. Results of the 5 Data Quality Checks

| Quality Check                 | Status        | Findings                                                                                                                                                |
| ----------------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1\. CRS Correctness**       | **Passed**    | Layer correctly reprojected to EPSG:32631 with units in meters.                                                                               |
| **2\. Null / Missing Values** | **Inspected** | Core administrative attributes (LGA names, state codes) are complete; non-essential statistical fields containing `NULL` values were flagged. |
| **3\. Duplicate Features**    | **Passed**    | Confirmed 25 unique LGA polygon features matching Delta State's administrative divisions with no duplicate IDs.                                    |
| **4\. Geometry Validity**     | **Passed**    | Geometries checked; no invalid self-intersecting lines or topology errors found.                                                                   |
| **5\. Spatial Coverage**      | **Passed**    | Coverage extends across the entire boundary of Delta State without truncation.                                                                     |

### 4\. Problems Encountered &amp; Resolution

* **Issue**: Raw national context layer contained `NULL` attribute fields and spanned across the entire country, slowing down processing.
* **Action Taken**:
  * **Flagged**: Noted non-critical `NULL` fields in the documentation so downstream analyses avoid using those columns.
  * **Fixed**: Applied the `Clip` tool using the reprojected Delta State boundary overlay, removing all features outside the state and speeding up processing.

### 5\. Storage Location of Analysis-Ready Dataset

* **File Path**: `data/processed/delta_state_analysis_ready.gpkg`.
* **Format**: **GeoPackage (** **.gpkg** **)**, stored as a single self-contained file that retains coordinate reference metadata reliably without sidecar file issues.


# Month 2: Preparation of environment, and early Python


## Week 5
* I set up Python. VS Code and terminal. I created a hello.py script, and it runs.

---
# Week 6: 
## Project setup with uv and added pandas. check.py prints the pandas version.
---

This document provides a detailed step-by-step summary and breakdown of **Week 6** in the GeoDev Lab Cohort 1 program. Week 6 focuses on Python package management, virtual environments, project isolation, and environment reproducibility using Astral `uv`.

---

## Overview & Core Concepts

* **Instructor / Channel**: GeoDev Lab Africa
* **Core Topic**: Python Environments and Project Setup with `uv`
* **Core Philosophy**: A clean, isolated environment for every project ensures reproducibility and prevents version conflicts.

---

## Part 1: Theory of Packages & Virtual Environments

### 1. What is a Package?
* **Source Code vs. Package**: The code you write yourself is your **source code** (`src`). A **package** is third-party code written, tested, and shared by others that you install to extend Python's functionality and save development time.
* **Modules vs. Packages**: A single `.py` file is a **module**. A **package** is a collection of one or more modules bundled together with core functions, utilities, and I/O handlers.

### 2. Why Are Virtual Environments Needed?
* **An Isolated Workspace**: A virtual environment (`.venv`) is an isolated folder containing its own dedicated Python interpreter and set of installed packages.
* **Preventing Dependency Conflicts**: Different projects often require different versions of the same library (e.g., Project A needs `pandas 1.0`, while Project B needs `pandas 1.2`). Installing packages globally causes version clashes and breaks workflows.
* **Reproducibility**: Environment configuration files allow collaborators on any machine to rebuild an identical environment.
* **Cheap to Create & Dispose**: Virtual environments take seconds to create and can be deleted and rebuilt cleanly using lockfiles.

### 3. Comparison of Package Managers in Python
| Tool | Developer | Key Features & Trade-offs |
| :--- | :--- | :--- |
| **`pip`** | Python Default | Standard installer included with Python. Cannot manage or create virtual environments natively, is slower, and installs globally by default. |
| **`conda`** | Anaconda | Handles complex binary C/C++ compiled dependencies (e.g., GDAL, GEOS, C/C++ libraries used in AI/deep learning), but can be heavy and slow. |
| **`uv`** | Astral | Modern, extremely fast package manager written in **Rust**. Combines package installation, environment creation, lockfiles, and execution into a single, unified tool. |

---

## Part 2: Installing & Initializing Astral `uv`

### 1. Installation on Windows
* Open **Windows PowerShell** (preferably as Administrator).
* Copy and execute the official Astral installer command from the `uv` documentation.
* Verify installation in the terminal:
  ```bash
  uv --version
  ```

---

## Part 3: The Core `uv` Workflow & Commands

Every `uv`-managed project relies on four fundamental commands:

### 1. `uv init` — Initialising a Project
Running `uv init` inside a folder converts it into a `uv`-managed Python project.

**Key Created Files**:
* **`pyproject.toml`**: The central configuration file. Stores project metadata (name, version, description), required Python version (`>=3.12`), and direct third-party dependencies.
* **`uv.lock`**: The detailed lockfile. Pinpoint records exact package versions, dependency chains, source URLs, `.whl` wheel archives, and SHA cryptographic hashes to guarantee 100% exact environment reproducibility across all operating systems.
* **`main.py`**: Boilerplate starter Python script.
* **`README.md`**: Project documentation file.
* **`.gitignore`**: Specifies files/folders (such as `.venv`) that Git should ignore.
* **`.python-version`**: Specifies the pinned Python version for the project.

### 2. `uv add <package>` — Adding Dependencies
Downloads the package into the local `.venv` directory and automatically records it under `dependencies` in `pyproject.toml`.

```bash
uv add pandas
```
* **Transitive Dependencies**: Installing a top-level package automatically pulls in its required chain of sub-dependencies (e.g., `pandas` automatically installs `numpy`, `python-dateutil`, `six`, and `tzdata`).
* **Explicit vs. Implicit Dependencies**: Following the *Zen of Python* ("Explicit is better than implicit"), directly used packages should be added explicitly with `uv add` even if pulled in by another package (such as `geopandas`).
* **Security Warning (Typosquatting)**: Typos such as `uv add panda` instead of `pandas` can inadvertently install malicious third-party packages into your project.

### 3. `uv run <script.py>` — Executing Scripts
Executes a Python script inside the project's isolated `.venv` environment.

* **`python main.py`**: Uses the system/global Python interpreter. Fails with `ModuleNotFoundError` if packages were installed inside the project environment.
* **`uv run main.py`**: Uses the isolated `.venv` interpreter where project dependencies reside.

### 4. `uv remove <package>` — Removing Dependencies
Uninstalls a third-party package and cleans up its unused transitive dependencies from `.venv` and `pyproject.toml`.

```bash
uv remove pandas
```

### 5. `uv sync` — Rebuilding Environments
Reads `pyproject.toml` and `uv.lock` to instantly recreate or sync the virtual environment (`.venv`) if deleted or transferred to a collaborator's machine.

---

## Part 4: Hands-On Data Processing Examples

### 1. Tabular Data with Pandas
Reading structured CSV datasets using pandas:

```python
import pandas as pd

# Read CSV dataset into a DataFrame
df = pd.read_csv("states.csv")

# Print DataFrame details
print(f"Pandas Version: {pd.__version__}")
print(df.head())       # Display first 5 rows
print(df.describe())   # Statistical summary of numerical columns (e.g., area)
print(df.info())       # Column data types and non-null counts
```

### 2. Spatial Data with GeoPandas
Reading vector spatial datasets (GeoJSON) using GeoPandas:

```python
import geopandas as gpd

# Read vector dataset into a GeoDataFrame
gdf = gpd.read_file("Africa_countries.geojson")

# Inspect spatial metadata and geometry
print(f"Shape (rows, cols): {gdf.shape}")  # e.g., (54, 6)
print(gdf.head())                           # Includes attribute columns + 'geometry'
```

# Week 7 

## analyse.py reads wards.csv, converts each area and classifies each ward

This document provides a detailed step-by-step summary and breakdown of **Week 7** in the GeoDev Lab Cohort 1 program. Week 7 bridges foundational programming theory with real-world spatial data processing using Python and `uv`.

---

## Overview & The Golden Rule

* **Instructor**: Williams (GeoDev Lab Africa) [10]
* **Core Philosophy**: *"Type everything yourself—don't copy and paste a single line."* Hands and eyes learn by typing.
* **Execution Environment**: Scripts are run inside isolated project environments using the `uv` tool via terminal (`uv run script.py`).
* **Scratchpad vs. Script**: `learn.py` is used as an unsubmitted scratchpad for learning concepts, while `analyse.py` and `wards.csv` form the final submitted program.

---

## Part 1: The Six Core Programming Ideas

Every Python program ever written is built from six fundamental concepts:

### 1. Variables
* **Definition**: A variable is a named memory location in RAM—a labelled box holding a data value.
* **Assignment Operator (`=`)**: Assigns a value to a variable name (e.g., `state = "Oyo"`).
* **Naming Rules & Conventions**:
  * Use lowercase letters with underscores for multi-word names (`buffer_distance`, `ward_name`).
  * Cannot contain spaces or start with numbers.
  * Names are case-sensitive (`State` $\neq$ `state`).
* **Sequential Execution**: Python executes line by line from top to bottom. Updating a variable overwrites its previous contents.

```python
# Variable assignment and reassignment
state = "Oyo"
print(state)  # Outputs: Oyo

state = "Lagos"
print(state)  # Outputs: Lagos
```

---

### 2. Data Types
Data types dictate what operations Python can perform on a value.

| Data Type | Class | Description | Example |
| :--- | :--- | :--- | :--- |
| **String** | `str` | Text enclosed in matching quotes (`"` or `'`) | `"Bodija"`, `"12.4"` |
| **Integer** | `int` | Whole numbers without decimals or commas | `774`, `100` |
| **Float** | `float` | Numbers containing decimal points | `3080.5`, `12.4` |
| **Boolean** | `bool` | Logical truth values (must be capitalized) | `True`, `False` |

* **Type Checking**: Use `type(variable)` to inspect data types.
* **Type Conversion**: Data read from files arrives as strings. Use `float()` or `int()` to convert strings into numbers before doing math.
* **Concatenation vs. Addition**:
  * `"5" + "5"` $\rightarrow$ `"55"` (string concatenation).
  * `5 + 5` $\rightarrow$ `10` (numeric addition).

```python
# Type conversion example
area_text = "12.4"              # String read from file
area_num = float(area_text)     # Convert to float number
area_ha = area_num * 100        # Unit conversion (1240.0)
```

---

### 3. Lists
* **Definition**: Ordered collections of items enclosed in square brackets `[...]` and separated by commas.
* **Zero-Based Indexing**: Python counts positions starting at `0`.
  * First item: `items[0]`
  * Second item: `items[1]`
* **List Methods & Functions**:
  * `len(my_list)`: Returns the total number of items.
  * `my_list.append(item)`: Adds a new item to the end of the list.
* **IndexError**: Requesting an index that does not exist (e.g., `words[4]` on a 4-item list) raises an `IndexError: list index out of range`.

```python
wards = ["Agodi", "Bodija", "Sabo", "Mokola"]
print(len(wards))    # 4
print(wards[0])      # "Agodi"
wards.append("Ojoo") # Adds "Ojoo" to the list
```

---

### 4. Loops
* **Definition**: A structure that repeats a block of code for every item in a list or sequence.
* **Indentation Rules**: In Python, 4 spaces of indentation define code belonging inside the loop block. Outdented code runs after the loop completes.

```python
areas = [12.4, 8.1, 5.7, 9.3]
for area in areas:
    ha = area * 100
    print(f"{area} sq km is {ha} hectares")
print("Done processing all areas.") # Runs once after loop finishes
```

---

### 5. Conditional Statements & Logic
* **Definition**: Allows code to make decisions based on boolean checks (`if`, `elif`, `else`).
* **Comparison Operators**:
  * `==` : Checks equality (`state == "Oyo"`).
  * `!=` : Checks inequality (`state != "Lagos"`).
  * `>`, `<`, `>=`, `<=`: Numeric comparison checks.

```python
area = 12.4
if area > 9:
    size = "large"
else:
    size = "small"
print(f"Ward size: {size}")
```

---

### 6. Functions
* **Definition**: Reusable, named blocks of code defined using the `def` keyword that return outputs using `return`.
* **Parameters & Scope**:
  * Functions accept input arguments.
  * Variables created inside functions exist in local scope.

```python
def sqkm_to_hectares(area_sqkm):
    return area_sqkm * 100

print(sqkm_to_hectares(12.4)) # 1240.0
```

---

## Debugging: The 5 Common Python Error Types

When a script fails, **always read the last line of the terminal traceback first**, then check the line number listed directly above it.

1. **`NameError`**: Calling a variable or function name that has not been defined or contains a typo (e.g., `total` vs `total_area`).
2. **`TypeError`**: Operating on incompatible data types, such as attempting string concatenation on an integer without `str()`.
3. **`IndentationError`**: Missing the required 4-space indentation block after `for`, `if`, or `def` lines.
4. **`SyntaxError`**: Missing colons (`:`) at the end of loop/condition headers or mismatched quotation marks.
5. **`ValueError`**: Invalid type conversion, such as passing a decimal string `"12.4"` directly to `int()` instead of `float()`.

---

## Part 2: Hands-On Practical (Building `analyse.py`)

In Part 2, all six ideas are integrated into a working spatial analysis program that reads `wards.csv`, converts units, classifies wards, and prints results [1, 8].

### Step 1: Create the Data File (`wards.csv`)
Create a plain text CSV file with column headers and no extra spaces around commas:

```csv
ward,area_km2
Agodi,12.4
Bodija,8.1
Sabo,5.7
Mokola,9.3
```

---

### Step 2: Build the Processing Script (`analyse.py`)
Write the complete script combining file I/O, list slicing, string cleaning, type casting, arithmetic, and conditional logic:

```python
# Step 1: Open the CSV file safely using a context manager
with open("wards.csv") as f:
    lines = f.readlines()

# Step 2: Skip the header row using list slicing lines[1:] and loop over data rows
for line in lines[1:]:
    # Step 3: Strip newline characters and split row by commas
    parts = line.strip().split(",")
    ward = parts[0]
    
    # Step 4: Cast area text string to float
    area = float(parts[1])
    
    # Step 5: Apply conditional logic threshold (> 9 km2)
    if area > 9:
        size = "large"
    else:
        size = "small"
        
    # Step 6: Display result
    print(f"{ward} is {size}")
```

---

### Step 3: Terminal Execution & Output Verification

Run the completed script using `uv`:

```bash
uv run analyse.py
```

**Expected Terminal Output**:
```text
Agodi is large
Bodija is small
Sabo is small
Mokola is large
```

# Week 8

## inspect_data.py summarises states.csv into the smallest, largest, and number of states

This document provides a detailed step-by-step summary and breakdown of **Week 8** in the GeoDev Lab Cohort 1 program. Week 8 marks the transition from basic synthetic examples to inspecting and cleaning real-world spatial datasets gathered in Month 1 using Python, `csv.DictReader`, dictionaries, and `uv`.

---

## Overview & Core Philosophy

* **Instructor**: Williams Adajan (GeoDev Lab Africa)
* **Milestone**: "Where Month 1 and Month 2 meet"—pointing the six core Python programming concepts at real messy GIS data.
* **Golden Debugging Habit**: Always read the last line of the error traceback first, and use `print()` statements to inspect variables at runtime whenever logic produces unexpected values.
* **Scratchpad vs. Script**: `l.py` / `learn.py` serves as the practice scratchpad, while `inspect_data.py` and your dataset CSV form the final submitted program.

---

## Part 1: Core Theoretical Concepts

### 1. `print()` vs. `return` (The Single Most Common Beginner Mistake)
Functions can display information or pass data back to the calling program, but they behave fundamentally differently in memory:

* **`print()`**: Displays a value on the screen/terminal for visual inspection. It does **not** return a value to memory. Assigning the result of a printing function to a variable stores `None`.
* **`return`**: Sends a calculated result back to the caller, allowing it to be stored in a variable and used in downstream calculations.
* **The `NoneType` Error**: Attempting math on a variable assigned to a function that only printed results in a `TypeError: unsupported operand type(s) for +: 'NoneType' and 'int'`.

```python
# Function with print (returns None)
def with_print(x):
    print(x * 100)

a = with_print(5)  # Prints 500, but 'a' holds None!

# Function with return (saves to memory)
def with_return(x):
    return x * 100

b = with_return(5) # 'b' holds 500
print(b + 1)       # Outputs: 501
```

---

### 2. Reading CSV Files: String Splitting vs. `csv.DictReader`
While `split(",")` works for basic, uniform CSVs, real data requires robust parsing tools:

* **Problem with `split(",")`**: If a cell contains a comma inside quotes (e.g., `"Ibadan, Oyo"`), `split(",")` splits that single cell into two separate elements, corrupting column alignments without throwing an explicit syntax error.
* **Solution (`csv.DictReader`)**: Reads each row as a Python dictionary. Values are accessed by their exact column header name (e.g., `row["area_km2"]`), ignoring column ordering shifts and respecting quoted text commas.

---

### 3. Handling Invisible Character Markers (`encoding="utf-8-sig"`)
External software like Microsoft Excel or QGIS frequently embeds an invisible Byte Order Mark (BOM) (`\ufeff`) at the beginning of exported CSV files.

* **Symptom**: Python raises a `KeyError: 'ward'` even though the `'ward'` header is visually visible in the CSV editor.
* **Fix**: Always open CSV files using `encoding="utf-8-sig"`. This instructs Python to detect and automatically strip invisible BOM markers:

```python
import csv

with open("Places.csv", encoding="utf-8-sig") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row["ward"])
```

---

### 4. Working with Dictionaries
Dictionaries store data using descriptive **key-value pairs** inside curly braces `{}`.

* **Lists vs. Dictionaries**: Lists hold multiple ordered items accessed by integer positions (`list[0]`). Dictionaries hold properties of an entity accessed by descriptive string labels (`dict["area"]`).
* **Accessing & Modifying**:
  * Read value: `ward["area"]`.
  * Add or update key: `ward["population"] = 45000`.
  * Iterating keys/values: `for key, value in ward.items():`.
* **`KeyError`**: Accessing a non-existent key raises a `KeyError`.

---

### 5. Working with JSON Data
JSON (JavaScript Object Notation) is a semi-structured hierarchical data format widely used for web APIs and spatial GeoJSON files.

* **Reading JSON**: Use `import json` and `json.load(f)`. Python automatically parses JSON objects into nested dictionaries and lists.
* **Numeric Integrity**: Unlike CSV files where all cell values arrive as strings (`str`), JSON preserves native numbers (`int`, `float`) without requiring manual type casting.

---

### 6. Logical Bugs & Debugging with `print()`
Logical bugs occur when code executes cleanly without errors, but produces mathematically incorrect results.

* **Common Pitfall**: Resetting accumulator variables (like `total = 0`) *inside* a `for` loop instead of *outside*, causing only the last loop iteration's value to survive.
* **Debugging Strategy**: Place temporary `print()` statements inside loops to monitor variable progression at each step.

---

### 7. Data Cleaning: Handling Messy & Missing Data
Real data contains whitespace padding, empty cells, `"NA"` strings, and thousands-separator commas.

* **Stripping Whitespace**: Use `.strip()` to clean leading and trailing spaces from text inputs.
* **Removing Commas**: Numbers like `"5,580,894"` fail during `float()` conversion. Use `.replace(",", "")` first.
* **Handling Empty Cells & `"NA"`**: Attempting `float("")` or `float("NA")` raises a `ValueError` [42]. Use `if not raw_val or raw_val == "NA": continue` to log and skip invalid cells gracefully.
* **Honest Data Reporting**: Track and report the count of skipped rows so stakeholders know how many rows were excluded.

---

## Part 2: Hands-On Practical (`inspect_data.py`)

In Part 2, a complete data inspection script is constructed to read a CSV dataset, clean numeric columns, skip missing entries, and calculate summary metrics using dictionaries.

### Step 1: Naming the Script (`inspect_data.py` vs `inspect.py`)
* **Crucial Rule**: Name the script **`inspect_data.py`**, **never `inspect.py`**.
* **Reason**: Python contains a built-in standard library module named `inspect`. Creating a local file named `inspect.py` causes module shadowing (a name collision), breaking Python's internal imports.

---

### Step 2: Complete Code Implementation (`inspect_data.py`)

Below is the complete, clean script structure for reading a dataset, cleaning numeric values, and returning summary dictionaries:

```python
import csv

def inspect_column(file_name, column_name):
    """
    Opens a CSV file, cleans numeric values for a specified column,
    skips empty/missing cells, and returns a summary dictionary.
    """
    values = []
    skipped_count = 0

    with open(file_name, encoding="utf-8-sig") as f:
        reader = csv.DictReader(f)
        
        for row in reader:
            # Extract raw string value and strip whitespace
            raw_val = row[column_name].strip()

            # Skip empty cells or 'NA' entries
            if not raw_val or raw_val == "NA":
                skipped_count += 1
                continue

            # Remove thousands-separator commas and convert to float
            clean_val = float(raw_val.replace(",", ""))
            values.append(clean_val)

    # Return summary dictionary
    return {
        "count": len(values),
        "min": min(values),
        "max": max(values),
        "avg": round(sum(values) / len(values), 2),
        "skipped": skipped_count
    }

# Execute function for two distinct numeric columns
col1_summary = inspect_column("states.csv", "area_km2")
col2_summary = inspect_column("states.csv", "lgas")

# Print summary dictionaries to terminal
print("Column 1 Summary:", col1_summary)
print("Column 2 Summary:", col2_summary)
```

---

### Step 3: Terminal Execution & Verification

Run the inspection script inside your project environment using `uv`:

```bash
uv run inspect_data.py
```

**Expected Terminal Output**:
```text
Column 1 Summary: {'count': 10, 'min': 5.7, 'max': 12.4, 'avg': 8.88, 'skipped': 0}
Column 2 Summary: {'count': 10, 'min': 150.0, 'max': 450.0, 'avg': 285.5, 'skipped': 0}
```

---
# Week 9

## summary.py refactors data inspection into four clean functions for depth and yield

This guide provides a comprehensive, step-by-step walkthrough for completing the **Week 9 Capstone (Code Refactoring and Month 2 Consolidation)** in the GeoDev Lab Cohort 1 program.

---

## 1. What is Code Refactoring?

* **Definition**: Refactoring means improving the internal structure, readability, and organisation of working code without changing what it does.
* **The Iron Rule**: Run the script before refactoring and record the output. Refactor the script and run it again. **The output must be identical**. If the output changes, you did not refactor—you broke something.
* **Why Refactor?**: 
  1. Replaces repetitive, copy-pasted blocks with reusable modular functions.
  2. Isolates tasks so bugs are easy to find and fix.
  3. Uses clear, descriptive variable names (e.g., `row` instead of `r`, `values` instead of `vaws`).
  4. Prepares the codebase for Month 3, where code complexity increases.

---

## 2. Script Architecture: `summary.py`

In Week 8, data reading, cleaning, and summarization were bundled inside a single function. In Week 9, `summary.py` refactors this into **three single-purpose functions** coordinated by an overarching runner function (**`summarise_all`**):

1. **`read_rows(file_name)`**: Opens the CSV file safely with `encoding="utf-8-sig"` and returns all rows as a list of dictionaries via `csv.DictReader`.
2. **`clean_values(rows, column)`**: Extracts cell values for a specific column, strips whitespace, skips empty or `"NA"` cells with `continue`, removes commas, converts numbers to `float`, and returns a clean list of numbers.
3. **`summarise(values)`**: Takes a list of numeric values and returns a dictionary with summary statistics (`count`, `smallest`, `largest`, `average`).
   * **Defensive Edge-Case Check**: If `len(values) == 0`, it safely returns `{"count": 0, "smallest": None, "largest": None, "average": None}` to prevent `min()`, `max()`, and division-by-zero crashes.
4. **`summarise_all(file_name, columns)`**: Reads the file once, loops through the provided column names, cleans each column's values, summarizes them, and stores the results in a nested dictionary keyed by column name.

---

## 3. Complete Source Code: `summary.py`

```python
import csv

def read_rows(file_name):
    """Opens a CSV file and returns all rows as dictionaries."""
    with open(file_name, encoding="utf-8-sig") as f:
        reader = csv.DictReader(f)
        return list(reader)

def clean_values(rows, column):
    """Extracts, cleans, and converts a column's values into floats."""
    values = []
    for row in rows:
        raw_val = row[column].strip()
        # Skip empty cells or NA values
        if not raw_val or raw_val == "NA":
            continue
        # Remove commas and convert to float
        clean_num = float(raw_val.replace(",", ""))
        values.append(clean_num)
    return values

def summarise(values):
    """Calculates count, smallest, largest, and average for a list of numbers."""
    if len(values) == 0:
        return {
            "count": 0,
            "smallest": None,
            "largest": None,
            "average": None
        }
    
    return {
        "count": len(values),
        "smallest": min(values),
        "largest": max(values),
        "average": round(sum(values) / len(values), 2)
    }

def summarise_all(file_name, columns):
    """Coordinates reading, cleaning, and summarising across multiple columns."""
    rows = read_rows(file_name)
    report = {}
    for column in columns:
        cleaned = clean_values(rows, column)
        report[column] = summarise(cleaned)
    return report

# --- Execution on Your Month 1 Data ---
# Replace 'mydata.csv' and the column names with your actual dataset details
file_path = "mydata.csv"
target_columns = ["depth", "yield"]  # Use at least two numeric columns from your data

# Generate summary report dictionary
report = summarise_all(file_path, target_columns)

# Print one formatted line per column
for column, stats in report.items():
    print(column, stats)
```

---

## 4. Step-by-Step Execution & Deliverables

### Step 1: Run the Script with `uv`
In your VS Code terminal, run:
```bash
uv run summary.py
```
**Expected Terminal Output**:
```text
depth {'count': 120, 'smallest': 14.5, 'largest': 95.0, 'average': 48.25}
yield {'count': 120, 'smallest': 0.8, 'largest': 12.4, 'average': 4.15}
```

### Step 2: Capture Screenshot (`week9.png`)
* Take a clear screenshot of your VS Code window showing the terminal after running `uv run summary.py`.
* Ensure the printed summary lines with column names, counts, smallest, largest, and average are visible.
* Save this image file as **`week9.png`** inside your repository's **`screenshots/`** directory.

### Step 3: Update `README.md`
Open the root `README.md` file in your repository. Under your **Month 2** heading, add the Week 9 line and your **Month 2 reflection** section:


# Month 2 Capstone Practical Guide

## Month 2: development environment and early Python

Week 5: set up Python, VS Code and the terminal. hello.py runs.
Week 6: set up the project with uv and add pandas. check.py prints the pandas version.
Week 7: analyse.py reads wards.csv, converts each area and classifies each ward.
Week 8: inspect_data.py summarises depth and yield in my Oyo borehole data.
Week 9: summary.py refactors data inspection into four clean functions for depth and yield.

### Month 2 reflection
This month, the difference between printing and returning values finally clicked for me; seeing how a function that only prints returns `None` made debugging much clearer. Writing list comprehensions and coordinating nested loops still feels slightly fuzzy, especially when navigating multi-step dictionary lookups. Running the Month 2 capstone on my borehole dataset reveals that the average well depth across the surveyed locations is approximately 48 meters, with yields ranging from low hand-pump levels to high-capacity municipal boreholes.
```
*(Customize the reflection sentences to describe your own learning experience and actual dataset findings).*

---

## 5. Repository Structure & Final Submission

### Final GitHub Repository Structure:
```text
your-month1-repository/
├── pyproject.toml                 # From Week 6
├── uv.lock                        # From Week 6
├── check.py                       # From Week 6
├── wards.csv                      # From Week 7
├── analyse.py                     # From Week 7
├── mydata.csv                     # Month 1 / Week 8 dataset
├── inspect_data.py                # From Week 8
├── summary.py                     # Week 9 Capstone script
├── hello.py                       # From Week 5
├── README.md                      # Updated with Week 9 & Month 2 reflection
└── screenshots/
    ├── week5.png
    ├── week6.png
    ├── week7.png
    ├── week8.png
    └── week9.png                  # Week 9 terminal screenshot
```

# Month 3: geospatial Python and automation 
## Week 10: GeoPandas. Loaded, checked, joined and mapped my Health Facilities in ibadan North in code.

# Practical Guide

This guide provides a comprehensive breakdown of **Week 10 (GeoPandas, Layers as Tables, and Automated Mapping)** in Month 3 of the GeoDev Lab Cohort 1 program [1, 18, 19]. Week 10 transitions from GUI-based GIS clicking (Month 1) and core Python scripting (Month 2) to programmatic geospatial manipulation using GeoPandas, Pandas, and Matplotlib.

---

## 1 Overview &amp; Workflow Objectives

* **Core Goal**: Perform end-to-end vector GIS operations entirely in Python code—loading spatial data, inspecting layer properties, converting coordinate tables into point features, performing robust attribute joins, and rendering map outputs.
* **Key Principle**: Code forms a repeatable spatial pipeline that can be executed on any dataset in seconds without manual clicking.
* **Directory Rule**: Work is organized inside `month-03/week-10/` within your existing GitHub repository from Months 1 and 2. Do **not** create a new repository [user prompt].

---

## 2 Theoretical Concepts &amp; Core Syntax

### A. Pandas vs. GeoPandas

* **Pandas (`pd`)**: Teaches Python how to handle tabular data (`DataFrame`).
* **GeoPandas (`gpd`)**: Extends Pandas to handle spatial geometries (`GeoDataFrame`). Includes a special `geometry` column containing points, lines, or polygons.

### B. Reading Spatial &amp; Tabular Files

* **CSV Files**: `pd.read_csv("data/raw/world_population.csv")`.
* **GeoPackage Layers**: `gpd.read_file("data/processed/wards.gpkg", layer="wards")`. GeoPackage (`.gpkg`) is preferred over Shapefiles because it avoids 10-character column name truncations, has no 2GB file limit, and stores multiple layers in a single file.

### C. Layer Inspection Checklist

Before running spatial analysis, run these standard diagnostic checks:

1. **`.head()`**: View top rows.
2. **`.shape`**: Return `(rows, columns)` tuple.
3. **`list(df.columns)`**: List all field names.
4. **`.dtypes`**: Verify field data types (e.g., numeric vs. string object).
5. **`.geometry.type.value_counts()`**: Inspect spatial geometry types (Polygon, Point, etc.).
6. **`.crs`**: Check the Coordinate Reference System (e.g., `EPSG:4326`).
7. **`.total_bounds`**: Check spatial extent bounding box `[xmin, ymin, xmax, ymax]` to catch coordinate swap issues.

### D. Converting CSV Coordinates to Points (`gpd.points_from_xy`)

Converting lat/long CSV columns into a spatial `GeoDataFrame`:

```
import geopandas as gpd
import pandas as pd

df = pd.read_csv("data/raw/health_facilities.csv")
gdf = gpd.GeoDataFrame(
    df,
    geometry=gpd.points_from_xy(df["longitude"], df["latitude"]),
    crs="EPSG:4326"
)
gdf.to_file("data/processed/facilities.gpkg", layer="facilities")

```

### E. Robust Attribute Joins &amp; String Normalization

Attribute joins can fail silently due to case differences, trailing spaces, or hyphenation [33, 38, 46]. Always clean join keys on both tables before merging:

```
def clean_name(name):
    if not name:
        return ""
    return name.strip().upper().replace("-", " ")

# Apply cleaning function to create standardized join keys
words_gdf["join_key"] = words_gdf["word_name"].apply(clean_name)
pop_df["join_key"] = pop_df["word"].apply(clean_name)

# Merge tables
joined = words_gdf.merge(pop_df, on="join_key", how="left")

# Verify match counts
match_count = joined["population_2024"].notna().sum()
print(f"Matched: {match_count} of {len(words_gdf)}")

```

### F. Programmatic Mapping with Matplotlib

Render static maps using Matplotlib subplots and export clean PNG images:

```
import matplotlib.pyplot as plt

fig, ax = plt.subplots(figsize=(7, 8))
words_gdf.plot(ax=ax, color="#E6F2F3", edgecolor="#037E8A")
facilities_gdf.plot(ax=ax, color="#094923", markersize=18)

ax.set_title("Health Facilities in Ibadan North")
ax.set_axis_off()

plt.savefig("facilities_map.png", dpi=150, bbox_inches="tight")

```

---

## 3 Directory Layout &amp; File Checklist

Your repository should be structured as follows:

```
your-repository/
├── README.md                      # Updated with Month 3 heading &amp; Week 10 line
├── data/                          # Small input/output files read by challenge scripts
│   ├── raw/
│   └── processed/
└── month-03/
    └── week-10/
        ├── explore_pandas.py      # Guided script 1: Pandas inspection
        ├── filter_sort.py         # Guided script 2: Filtering, sorting, total calculations
        ├── explore_layer.py       # Guided script 3: GeoPandas layer checks
        ├── geom_props.py          # Guided script 4: Area, length, centroids
        ├── csv_to_points.py       # Guided script 5: Lat/Long CSV to point GeoPackage
        ├── join_population.py     # Guided script 6: Cleaning and merging tables
        ├── make_map.py            # Guided script 7: Layer plotting &amp; facilities_map.png
        ├── save_outputs.py        # Guided script 8: Saving GPKG layer &amp; wards_table.csv
        ├── facilities_map.png     # Guided output map
        ├── wards_table.csv        # Guided output CSV table
        ├── my_explore.py          # Challenge script 1: Inspecting personal layer
        ├── my_points.py           # Challenge script 2: Personal points conversion
        ├── my_join.py             # Challenge script 3: Personal layer attribute join
        ├── my_map.png             # Challenge output map
        └── README.md              # Week 10 specific reflection/documentation

```

## Week 11  CRS Reprojections & Spatial Operations 


# Practical Guide

This guide provides a comprehensive technical breakdown of **Week 11 (Coordinate Reference Systems and Spatial Operations)** in Month 3 of the GeoDev Lab Cohort 1 program. Week 11 builds directly upon Week 10's GeoPandas data structures by introducing spatial projections, geometric transformations, vector overlay analysis, proximity calculations, and geometry validation.

---

## 1. Overview & Workflow Objectives

* **Core Goal**: Perform programmatic spatial operations on vector datasets in Python—managing Coordinate Reference Systems (CRS), reprojecting vector geometry, generating distance buffers, executing spatial joins, calculating nearest neighbors, conducting polygon overlays, clipping, dissolving, and fixing invalid geometries.
* **Key Paradigm**: Moving from unprojected geographic coordinates (degrees) to projected local coordinates (meters) ensures that spatial metrics like area, perimeter, buffer radius, and proximity distances reflect real-world physical measurements.
* **Directory Structure**: All scripts, outputs, and documentation for this module reside in `month-03/week-11/` within your existing GitHub repository from Months 1 and 2.

---

## 2. Theoretical Concepts & Core Syntax

### A. CRS Definition vs. Reprojection: `set_crs` vs. `to_crs`

Understanding the distinction between defining a CRS label and reprojecting coordinate values is essential for accurate spatial analysis.

| Function | When to Use | Mechanism / Action | Common Pitfall |
| :--- | :--- | :--- | :--- |
| **`set_crs()`** | When a layer has **no CRS metadata** assigned, but the original metadata indicates what it should be. | Attaches or updates the CRS metadata label without modifying the underlying coordinate numbers. | Using `set_crs()` on a layer with degree coordinates (`EPSG:4326`) to force `EPSG:32631` keeps numbers like `3.89°` intact but forces Python to interpret them as `3.89 meters`, shifting features into the ocean. |
| **`to_crs()`** | Whenever converting existing features from one coordinate system to another (e.g., degrees to meters). | Mathematically transforms every coordinate pair `(X, Y)` into the target projected coordinate space. | Forgetting to reproject before distance-based buffering or area calculations leads to invalid unit computations. |

#### Code Implementation (`set_vs_to.py`):
```python
import geopandas as gpd

# Correct usage 1: Setting missing CRS metadata
raw_layer = gpd.read_file("data/raw/unlabeled_layer.gpkg")
if raw_layer.crs is None:
    raw_layer = raw_layer.set_crs("EPSG:4326")

# Correct usage 2: Reprojecting degrees (EPSG:4326) into meters (UTM Zone 31N)
wards_utm = raw_layer.to_crs("EPSG:32631")
print(f"Reprojected CRS: {wards_utm.crs}")
```

---

### B. Geometric Area & Length Measurements (`.area`)

* **Why `.area` fails in `EPSG:4326`**: Geographic coordinate systems store coordinates as angular positions (latitude and longitude in degrees). Because the meridians converge toward the poles, 1 degree of longitude varies in ground distance depending on latitude (~111 km at the equator to 0 km at the poles). Consequently, computing `.area` on an `EPSG:4326` layer yields "square degrees"—a unit with variable physical dimensions across space—triggering a GeoPandas warning.
* **Correct Area Calculation**: Always reproject vector layers to a local Projected Coordinate System (PCS), such as UTM Zone 31N (`EPSG:32631`), where units are measured in meters.

```python
# Reproject to local UTM zone and calculate square kilometers
wards_utm = wards.to_crs(epsg=32631)
wards_utm["area_sqkm"] = wards_utm.geometry.area / 1e6
```

---

### C. Spatial Buffering & Overlay Analysis (`.buffer` & `gpd.overlay`)

* **Spatial Buffering**: GeoPandas `.buffer(distance)` expands point, line, or polygon geometries outwards using the active CRS units.
  * In `EPSG:4326`, running `.buffer(2000)` creates a 2,000-degree circle (wrapping around Earth multiple times).
  * In `EPSG:32631`, running `.buffer(2000)` creates a true 2,000-meter (2 km) physical buffer.
* **Coverage Gap Analysis**: Combining buffering with polygon overlays identifies areas outside facility coverage.

```python
# Create 2 km buffers around health facilities
facilities_utm = facilities.to_crs(epsg=32631)
facility_buffers = facilities_utm.buffer(2000)

# Dissolve buffers into a single coverage polygon
combined_coverage = gpd.GeoDataFrame(geometry=facility_buffers).dissolve()

# Spatial difference to find unserved ward areas
unserved_areas = gpd.overlay(wards_utm, combined_coverage, how="difference")
```

---

### D. Spatial Joins & Aggregation (`sjoin` & `sjoin_nearest`)

#### 1. Point-in-Polygon Spatial Join (`sjoin`)
Spatial joins merge attributes based on spatial relationships (`within`, `intersects`, `contains`).

```python
# Join health facility points to ward polygons
facility_wards = gpd.sjoin(facilities_utm, wards_utm, how="inner", predicate="within")
```
* **Handling Unmatched Facilities**: An inner join drops facility points that fall outside all ward polygons or sit precisely on a boundary line (e.g., counting 39 out of 41 total facilities).

#### 2. Resolving Missing Zero-Count Groups in `groupby().size()`
Grouping joined facility points by `ward_name` omits wards that contain zero facilities. To ensure all wards are represented in the final summary:

```python
# Count facilities per ward
counts = facility_wards.groupby("ward_name").size().reset_index(name="facility_count")

# Left-merge back onto the original ward layer and fill missing values
wards_summary = wards_utm.merge(counts, on="ward_name", how="left")
wards_summary["facility_count"] = wards_summary["facility_count"].fillna(0).astype(int)
```

#### 3. Proximity Analysis (`sjoin_nearest`)
Finds the nearest right-layer feature for every left-layer feature.

```python
# Calculate distance from ward centroids to nearest facility
ward_centroids = wards_utm.copy()
ward_centroids["geometry"] = ward_centroids.geometry.centroid

nearest_facilities = gpd.sjoin_nearest(
    ward_centroids, 
    facilities_utm, 
    how="left", 
    distance_col="distance_meters"
)
```
* **Tied Distances & Duplicates**: If two health facilities are located at the exact same shortest distance to a ward centroid, `sjoin_nearest` returns a row for each tied facility, resulting in more output rows than input centroids.

---

### E. Clipping, Dissolving & Fixing Invalid Geometries

#### 1. Clipping & Dissolving Vector Layers
* **`gpd.clip(gdf, mask)`**: Cuts features down to a target spatial boundary.
* **`gdf.dissolve(by="district")`**: Merges internal polygon boundaries sharing common attribute values.

#### 2. Geometry Validation & Repair (`fix_geometry.py`)
Invalid geometries (self-intersecting polygons, bowtie shapes) cause spatial joins and overlay operations to fail.

```python
# Inspect geometry validity
invalid_mask = ~gdf.is_valid
print(f"Invalid geometries found: {invalid_mask.sum()}")

# Repair invalid geometries using make_valid() or buffer(0)
gdf["geometry"] = gdf.geometry.make_valid()
# Alternative fix: gdf["geometry"] = gdf.geometry.buffer(0)
```

---

## 3. Directory Layout & File Checklist

Your Week 11 repository structure should follow this organization:

```text
your-repository/
├── README.md                          # Updated with Month 3 heading & Week 11 line
├── data/
│   ├── raw/
│   └── processed/
│       └── health_coverage.gpkg       # Processed GeoPackage layer output
└── month-03/
    └── week-11/
        ├── area_wrong_and_right.py    # Guided script 1: EPSG:4326 vs projected area calculation
        ├── set_vs_to.py               # Guided script 2: Demonstrating set_crs vs to_crs
        ├── one_point.py               # Guided script 3: Point distance calculation
        ├── spatial_ops.py             # Guided script 4: Spatial join & point-in-polygon counting
        ├── coverage_gap.py            # Guided script 5: Buffer & overlay difference analysis
        ├── nearest.py                 # Guided script 6: Nearest neighbor analysis via sjoin_nearest
        ├── clip_dissolve.py           # Guided script 7: Layer clipping & attribute dissolving
        ├── fix_geometry.py            # Guided script 8: Detecting & repairing invalid polygons
        ├── my_crs.py                  # Challenge script 1: Personal layer reprojection & area
        ├── my_count.py                # Challenge script 2: Personal layer spatial join & zero-fill merge
        ├── my_reach.py                # Challenge script 3: Personal layer buffering & gap analysis
        ├── my_validity.py             # Challenge script 4: Personal layer geometry cleanup
        ├── coverage_map.png           # Exported output map image
        └── README.md                  # Week 11 reflection, EPSG choice, and method limitations

