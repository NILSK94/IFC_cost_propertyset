# IFC Cost Calculator Pro

IFC Cost Calculator Pro is a lightweight browser-based tool for adding cost information to IFC building elements. It allows users to upload an IFC file, inspect its elements, assign unit costs based on quantities, and export an updated IFC file containing cost-related PropertySets.

## Features

- Upload and parse `.ifc` files directly in the browser
- Browse IFC element types such as walls, slabs, windows, doors, columns, beams, roofs, and spaces
- Search and filter elements by name
- Inspect available IFC properties and quantities
- Select individual or multiple elements
- Calculate costs based on:
  - Count
  - Area
  - Volume
  - Length
- Add cost data as IFC PropertySets
- Export a modified IFC file with embedded cost information
- Runs fully locally without a backend server

## Usage

1. Open `ifc_cost_tool.html` in a web browser.
2. Upload an IFC file using the upload area.
3. Select an IFC element type from the sidebar.
4. Select the elements you want to calculate costs for.
5. Open the cost panel.
6. Enter the unit cost and choose the quantity basis.
7. Preview the calculation.
8. Download the updated IFC file.

## Output

The exported IFC file receives the suffix:

```text
_mit_kosten.ifc
