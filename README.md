<h1 align="center">Aveva Marine - Shipbuilding and Offshore Design Suite on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-2ea44f?style=flat&labelColor=1f2328" alt="Version v1.0"></p>

<p align="center"><i>Aveva Marine - hull modeling, outfitting, steelwork workflows, offshore design</i></p>

<p align="center"><img src="./assets/cover.png" alt="Aveva Marine on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🔧 Windows Installer</h2>

<p align="center">
  <a href="https://javierwallace644.github.io/aveva-marine/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Aveva Marine

Aveva Marine is a shipbuilding and offshore design suite from Aveva, built for naval architects and marine engineers. It combines hull modeling, outfitting, and integrated steelwork workflows in a single Windows environment.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 64-bit (21H2) | Windows 11 64-bit (23H2) |
| CPU | Quad-core 2.5 GHz | 8-core 3.0 GHz or higher |
| RAM | 16 GB | 32 GB or more |
| GPU | DirectX 11, 2 GB VRAM | DirectX 12, 8 GB VRAM, certified workstation card |
| Storage | 100 GB SSD | 500 GB NVMe SSD |
| Project database | Local SQL Server Express | Dedicated SQL Server instance on LAN |

## Recipes

### Recipe 1: Create a new hull model from a template
​
Start a hull design project with standard block and compartment structure.

1. Open Aveva Marine and choose File > New > Hull Project.
2. In the template dialog, select the ship type template closest to your vessel.
3. Set the project name, database connection, and units, then click Create.
4. Confirm the default block grid loads in the Structure tree.

**Gotcha:** Templates carry fixed unit settings, so switching from metric to imperial after creation requires a new project.

### Recipe 2: Import a lines plan and build the hull surface

Bring in a 2D lines drawing and generate a faired hull surface from it.

1. Go to Hull > Import > Lines Plan and select your DXF or IGES file.
2. Map drawing layers to stations, waterlines, and buttocks in the mapping dialog.
3. Run Hull > Surface > Loft and pick the mapped curve families.
4. Adjust the fairing tolerance slider and apply until the surface report is clean.

**Gotcha:** Open curve endpoints fail the loft, so trim intersecting lines before importing.

### Recipe 3: Place a stiffener using the steelwork catalog

Add a longitudinal stiffener with a catalog profile to a hull plate.

1. Open the Steelwork ribbon and select Place Profile.
2. Pick the plate face, then choose the profile type (bulb, angle, or T-bar) from the catalog.
3. Set orientation and spacing in the placement dialog.
4. Click along the seam line and confirm the run to generate the part.

**Gotcha:** The catalog filters by project standard, so a missing profile usually means the wrong standard is active.

### Recipe 4: Route an outfitting pipe between two equipment items

Connect two placed equipment nozzles with a pipe run.

1. In Outfitting, select Pipe > Route and click the first nozzle.
2. Choose the specification and nominal diameter from the routing palette.
3. Click each bend point, then click the second nozzle to close the run.
4. Run the clash check before committing the route.

**Gotcha:** Nozzle direction defines the first leg, so flip the nozzle in the equipment model if the run starts backward.

### Recipe 5: Generate a production drawing from the 3D model

Produce a workshop drawing that stays linked to the model.

1. Open Drawings > New > Production Drawing.
2. Select the block or assembly in the model tree and pick the drawing template.
3. Choose the views (profile, section, detail) and sheet size, then generate.
4. Add dimensions with the annotation tools and publish to DWG or PDF.

**Gotcha:** Deleting model parts after generation leaves broken views until you run Update Drawing.

### Recipe 6: Run a clash check across hull and outfitting
​
Find interferences between steel structure and routed systems.

1. Open Clash Manager from the Analysis tab.
2. Select two discipline sets, for example Hull Steel and Outfitting Pipes.
3. Set the clearance tolerance and run the check.
4. Review each hit in the results grid and mark resolved or move the item.
​
**Gotcha:** Large assemblies can take a while, so restrict the check to one block at a time.

## FAQ

### How do I move an existing project to a different SQL Server instance?

Use the Project Administration tool, detach the project database, restore it on the target server, and repoint the project connection string.

### Can I share model data with a team working on separate blocks?

Yes. Split the model into blocks in the Structure tree and use the project database on a shared server so each user checks out only the block they edit.

### What file formats can I exchange with other CAD tools?

Aveva Marine imports and exports DXF, IGES, STEP, and DWG, plus neutral formats for hull surfaces and outfitting geometry.

### Why does my drawing lose its link to the model after renaming a part?

Renaming a part changes its identifier, so update the drawing reference or regenerate the view after the rename completes.

## Notes

Aveva Marine is a product of Aveva Group. Windows is a trademark of Microsoft Corporation. All other product names, logos, and brands are property of their respective owners.

<!-- m:310cdfc585 -->
