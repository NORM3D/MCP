# NORM3D MCP

Official remote **Model Context Protocol (MCP)** server for **[NORM3D](https://bim.norm3d.com)**.

Connect AI agents (e.g. Claude, ChatGPT, custom agents) directly to NORM3D's cloud processing engine to automate **Scan-to-BIM**, **BIM quality control** , and **point cloud cleaning**, with zero local GPU or heavy CAD software required.

---

## Key Capabilities

* **SCAN2BIM - Automated Scan-to-BIM** : Convert raw 3D point clouds (`.E57`, `.LAS`, `.LAZ`, `.RCS`, `.PLY`, ...) into structured BIM models in LOD 200 (`.RVT`, `.IFC`) or 2D plans (`.DXF`) with **SCAN2BIM2D**.
* **BIMAQ - BIM Assurance Quality** : Compare an existing 3D digital mockup against a point cloud to detect geometric deviations, generating a colorized point cloud, issue report (`.BCF`, `.XLSX`), or compare a 2D plan (`.DXF`) against a point cloud with **BIMAQ2D**.
* **CLEANER - Point Cloud Cleaning** : Automatically filter noise and remove unwanted elements from a point cloud using a reference BIM model.
* **100% Cloud & OpenBIM** : All heavy 3D computations run remotely on NORM3D servers. Inputs and outputs rely on open, vendor-neutral formats (i.e. `E57`, `IFC`, `BCF`).
* **URL Input** : Inputs (e.g. point coud) are given as input url to ease access with AI Agents.

---

## Remote Server Endpoint

This is a **hosted remote MCP server** (no local Docker or Python installation needed).

* **Remote MCP URL:** `https://mcp.norm3d.com/mcp`
* **Transport:** Streamable HTTP
* **Authentication:** OAuth 2.1

---

## Example Prompts

Once connected, you can instruct your AI assistant in natural language (e.g. ChatGPT):
* *"Generate the LOD 200 digital mockup of the point clouds located at `https://example.com/point_cloud.rcs`"*
* *"Here is the `database.xlsx` of several projects, run BIMAQ on each project. Generate a new .xlsx file with appending URL results on the right location"*

On AI assistant with upload of big file capability:
* *"Upload `building_floor1.e57` to NORM3D and run a SCAN2BIM reconstruction to generate an LOD 200 IFC file."*
* *"Run a BIMAQ quality check comparing `as_designed.ifc` with `site_scan.las` and export the BCF deviation report."*
* *"Clean the point cloud `raw_scan.e57` by removing temporary site clutter based on `reference_model.ifc`."*

---

## Available MCP Tools

* `process_scan2bim`: Run SCAN2BIM on a building composed by several point clouds to generate a digital mockup
* `process_scan2bim2d`: Run SCAN2BIM2D on a building composed by several point clouds to generate 2D plans
* `process_bimaq`: Run BIMAQ to check the quality of a digital mockup against point clouds
* `process_bimaq2d`: Run BIMAQ2D to check a 2D plan against point clouds
* `process_cleaner`: Run CLEANER to simplify points clouds in order to keep points near the digital mockup
* `cancel`: Cancel a processing from his Request ID
* `get_result`: Get state, current step and URLs of generated data of a processing from his Request ID
* `get_all_results`: Get state, current step and URL of generated data of all terminated processings associated to the NORM3D account
* `get_uc_amount`: Get UC amount associated to the NORM3D account
* `help_list_services`: List available NORM3D services
* `help_list_offers`: List available NORM3D offers
* `help_how_to_get_rvt`: Information to get RVT from SCAN2BIM result

---

## Support & Documentation

* **Website:** [https://bim.norm3d.com](https://bim.norm3d.com)
* **API & MCP Access:** Credientials available via your [profil](https://bim.norm3d.com/profil)
