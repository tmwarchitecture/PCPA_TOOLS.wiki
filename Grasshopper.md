This is the page for custom PCPA Grasshopper components. [Check below](https://github.com/tmwarchitecture/PCPA_TOOLS/wiki/Grasshopper#components) for a list of all components and their use.

# Installation
To automatically load all PCPA Grasshopper components (must have the [PCPA Rhino Toolbar](https://github.com/tmwarchitecture/PCPA_TOOLS/wiki/Toolbar#installation)):
1. Close all rhino sessions and reopen again.
2. From the PCPA Dropdown menu, choose **Reload Standards**
Note: Reload Standards will also change your default Rhino template
3. Many things will then be imported. You should see for example “Loaded PCPA Geometry GH Components”
Some things may fail or say “Broken”. Stay calm.

4. Open Grasshopper
5. Warnings may appear (depends on how many grasshopper plugins you have already installed). This should only happen the first time you run **Reload Standards**

**File Conflict** Warning : Choose the **Delete** button on the left. For each pop-up

**Component ID conflict** Warning : Choose the **Replace All** button. If this continues to come up when opening Grasshopper, paste **%appdata%\Grasshopper\Libraries** into windows explorer. Then delete the conflicting file (**00_PCPA Standard Set** should not be deleted).
___
# Database
### Get Levels
This will return the level data from the specified YAML file.
___
# DDD - Data Driven Design
### City Generator Snippet
### Isovist Snippet
### Street Generator Snippet
___
# Geometry
### 3D Plane Box Snippet
### Curve Boolean
### Curve Midpoint
### Curve Offset Direction
### Frit Pattern Snippet
### Is parallel surface snippet
### Penrose snippet
___
# Utilities
### Insert values to empty branches
### Stream Gate multiple snippet
### Unit Check snippet
## Escalator
Parametric escalator

Inputs:

* Line
* Height
## Stair
Parametric stairs

Inputs:

* Pline or line
* Width
* Height
___
# PCPA Standard Set
### TT Toolbox
### Paneling Tools
### Metahopper
### Kangaroo 0.99
### Human
### DeCodingSpaces
### Elk
### Elefront
### Topologizer