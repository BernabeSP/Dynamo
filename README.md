# Dynamo Scripts for Autodesk Revit

## Bracing - 4 Point Plate

An automated tool for creating a **Structural Framing** element from four independent steel plates in Autodesk Revit.

The script uses four steel plates created with **Steel > Plate** and generates a Structural Framing element based on their position and selection order.

This tool is intended only for independent plates. Plates that belong to structural connections are not supported.

## Requirements

- Autodesk Revit
- Dynamo for Revit
- Steel plates created using **Steel > Plate**
- Plates must contain holes
- Plates must be independent elements (not part of a structural connection)

## Inputs

The following parameters must be defined before running the script:

- **Level**  
  Level where the Structural Framing element will be created.

- **Structural Framing Type**  
  Family type used for the generated element.

- **Start Extension / End Extension**  
  Structural Framing extensions values in millimeters.

- **Comments**  
  Text assigned to the Comments parameter of the generated Structural Framing element.

## Usage

1. Open **Dynamo Player** in Revit and run **Bracing - 4 Point Plate**.
2. Define the required inputs.
3. Select four steel plates and confirm.

The selection order defines the creation sequence of the Structural Framing element, so plates must be selected in the desired order.

## Important Notes

- Only independent steel plates created with **Steel > Plate** are supported.
- Plates from structural connections are not compatible.
- Selected plates must contain holes.
- The generated element is created as a **Structural Framing** family instance.


## Demo

Workflow example:

![Bracing - 4 Point Plate Demo](Examples/Ejemplo%2001.gif)
