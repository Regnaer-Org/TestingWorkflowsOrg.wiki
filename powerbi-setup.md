# Power BI + OneDrive Setup Instructions for Agile Reporting

Use these step-by-step instructions to connect your local CSV files (latest_snapshot, changelog, sprint metadata, milestone metadata) stored in OneDrive to Power BI, and build a robust, interactive reporting model.

---

## 1. Connect Power BI Desktop to Your OneDrive Files

1. **Open Power BI Desktop** on your computer.
2. **Import Each CSV File:**
    - Go to the **Home** tab and click **Get Data > Text/CSV**.
    - In the file dialog, navigate to your OneDrive folder and select:
        - `latest_snapshot.csv`
        - `issue_changelog.csv`
        - `sprint_metadata.csv`
        - `milestone_metadata.csv`
    - For each file, click **Load** (or **Transform Data** if you want to clean before loading).

**Tip:**  
If you want Power BI Service (online) to auto-refresh using OneDrive, make sure you’re connecting to the OneDrive copy, not a local-only file.

---

## 2. Transform and Clean Data (Power Query Editor)

After you load the files, you should prepare and clean your data for analysis using the Power Query Editor.

### a. Open Power Query Editor

- On the Home tab, click **Transform Data**. This opens the Power Query Editor window.

### b. Inspect Column Types

- Check each query (table) on the left.
- Make sure columns are set to the correct data types:
    - Dates: `Date` or `Date/Time`
    - Numbers: `Whole Number` or `Decimal Number`
    - Text: `Text`
- If a column’s data type is wrong, click the column header, then use **Transform > Data Type** to fix.

### c. Remove Unnecessary Columns

- Review each table and remove columns you won’t use in reporting.
    - Right-click the column header and choose **Remove**.
- Typical columns to keep:
    - Identifiers (`content_id`, `issue_number`, `parent_id`)
    - Hierarchy info (`issue_type_name`, etc.)
    - Status, team, milestone, sprint, relevant dates

### d. Clean Up Rows

- Filter out any empty rows or rows with errors.
    - Use the filter dropdown on column headers.
- Remove duplicate rows if present:
    - Select columns that should be unique, then **Remove Duplicates** from the Home tab.

### e. Rename Columns (Optional, but Recommended)

- Rename ambiguous or cryptic columns to something clear and consistent.
    - Double-click the column header, or right-click and select **Rename**.

### f. Standardize Values

- Ensure fields like `milestone_title`, `sprint`, `team`, and `issue_type_name` use a consistent naming convention (no accidental typos or different spellings).
- Replace or fix values using **Transform > Replace Values** if needed.

### g. Apply Changes

- Click **Close & Apply** in the Home tab to save your changes and return to the main Power BI window.

---

## 3. Define Relationships Between Tables

Power BI uses relationships to connect data from different tables, enabling rich, multi-table analysis.

### a. Open the Model View

- Click the **Model** icon (looks like a diagram) in the left sidebar.

### b. Identify Keys & Relationships

- Common relationships:
    - `content_id` (in snapshot/changelog) links to `parent_id` in child records.
    - `sprint` (in snapshot/changelog) links to `sprint_metadata`.
    - `milestone_title` (in snapshot/changelog) links to `milestone_metadata`.
    - You may also link `team` fields if you have a teams metadata table.

### c. Create Relationships

- Drag the relevant field from one table to the matching field in another (e.g., drag `milestone_title` from `latest_snapshot` to `milestone_title` in `milestone_metadata`).
- In the dialog:
    - Confirm the columns (and direction: single or both).
    - Choose cardinality (`Many to One` is common for lookups).
    - Click **OK**.

### d. Verify and Manage Relationships

- Ensure all relevant relationships are created.
- If Power BI auto-detects relationships, review them for correctness.
- Edit or delete incorrect relationships by double-clicking the connection line.

### e. Hide Unnecessary Keys

- In the field list, right-click keys like `parent_id` or technical columns and select **Hide in Report View** if you don’t want them cluttering your visuals.

---

## 4. Build the Backlog Hierarchy (Optional but Powerful)

If you want to navigate the backlog hierarchy (Epic > Feature > Story/Bug > Task), use these steps:

### a. Understand Your Hierarchy

- Each record has:
    - `content_id` (unique ID for the item)
    - `parent_id` (ID of its parent; blank for top-level Epics)
    - `issue_type_name` (Epic, Feature, Story, Bug, Task)

### b. Create a Self-Referencing Relationship

- In **Model View**, create a relationship from `parent_id` in your main table (e.g., `latest_snapshot`) to `content_id` in the same table.
- This enables you to traverse parent-child relationships.

### c. Build a Hierarchy Field

- In **Data View**:
    1. Add a new column (using DAX) to build out the hierarchy path if desired.
        - Example:
          ```dax
          BacklogPath = PATH([content_id], [parent_id])
          ```
    2. Use DAX functions like `PATHITEM`, `PATHCONTAINS`, and `PATHLENGTH` to extract levels (Epic, Feature, etc.).

### d. Add a Hierarchy to the Field List

- In the Fields pane, right-click your table and select **New hierarchy** (or drag-and-drop fields as levels).
- Add columns for each hierarchy level (Epic, Feature, etc.).

### e. Use a Hierarchy Visual

- Add a Hierarchy Slicer, Matrix, or Tree visual to your report.
- Drag your hierarchy field onto the visual to enable drill-down from Epic to Task.

---

## 5. Create Key Measures and Calculations (DAX)

DAX (Data Analysis Expressions) is Power BI’s formula language for creating custom metrics.

### a. Common Measures

Some examples you may want:

- **Count of Completed Stories Per Sprint:**
    ```dax
    Completed Stories = CALCULATE(
        COUNTROWS('latest_snapshot'),
        'latest_snapshot'[issue_type_name] = "Story",
        'latest_snapshot'[status] = "Done"
    )
    ```

- **Burndown: Number of Open Issues Over Time:**
    ```dax
    Open Issues = CALCULATE(
        COUNTROWS('latest_snapshot'),
        'latest_snapshot'[status] <> "Done"
    )
    ```

- **Number of Issues Per Milestone:**
    ```dax
    Issues per Milestone = COUNTROWS('latest_snapshot')
    ```

- **Velocity: Stories Completed Per Sprint:**
    ```dax
    Stories Completed Per Sprint = CALCULATE(
        COUNTROWS('latest_snapshot'),
        'latest_snapshot'[issue_type_name] = "Story",
        'latest_snapshot'[status] = "Done"
    )
    ```

### b. Add Calculated Columns (If Needed)

- For example, to extract the sprint number from a sprint name:
    ```dax
    SprintNumber = VALUE(RIGHT('latest_snapshot'[sprint], LEN('latest_snapshot'[sprint])-6))
    ```

### c. Use Measures in Visuals

- Drag your new measures onto card, bar, or line chart visuals.
- Use slicers/filters to break down by team, milestone, sprint, etc.

### d. Advanced: Use the Changelog for Historical Analysis

- You can create measures that use the changelog to show trends over time, such as:
    - Issues moved between sprints/milestones
    - Delivery slippage
    - Change in backlog size

---

## 6. Build Visualizations

- Use **Tables** and **Matrices** to show lists of issues by Epic, Feature, Sprint, etc.
- Use **Bar/Column Charts** to show counts per sprint, milestone, team, or status.
- Use **Line Charts** for burndown/velocity over time.
- Use **Hierarchy Slicer** or **Tree Visuals** for navigating the backlog hierarchy.
- Use **Cards** for key metrics (total issues, completed stories, etc.).

---

Once your model is set up, save and publish your report to the Power BI Service. Power BI will auto-refresh from OneDrive, keeping your reports up to date as you update your CSV files.

---

**Need sample DAX, visuals, or want to automate more? Just ask!**