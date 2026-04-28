# POWERBI-Data-Transformation-and-Data-Modelling
The goal of this Data Transformation is to Remove Duplicates and handling missing values to put summarization statistics. Create a summarization table of order date and establish Relationship, Apply  cross-filter .
1. Remove Duplicates
2. Go to Home → Remove Rows → Remove Duplicates.

Select the relevant columns (e.g., Order ID, Customer ID) to ensure uniqueness.

2. Handle Missing Values
Options in Power Query:

Replace Values: Fill missing entries with defaults (e.g., replace null in Quantity with 0).

Remove Rows: Delete rows with critical nulls (e.g., missing Order Date).

Fill Down/Up: Carry forward values in hierarchical datasets.
4. Establish Relationships
Where: In the Model View of Power BI.

Steps:

Drag and drop fields (e.g., OrderDate in Orders table → Date in Calendar table).

Ensure one‑to‑many relationships are correctly set (e.g., one Date → many Orders).
5. Apply Cross‑Filter
Cross Filter Direction:

Found in Manage Relationships → Edit Relationship.

Options: Single or Both.

Example:

If you want filtering from Calendar to affect Orders, set Single.

If you want filtering to work both ways (e.g., Orders filtering Calendar), set Both.

Best Practice: Use Single unless analysis requires bi‑directional filtering, as “Both” can cause ambiguity.

