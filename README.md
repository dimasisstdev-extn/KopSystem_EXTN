> **Download:** Currently available via this repository.
> **Autodesk App Store:** *Coming soon* — a signed `.msi` installer will be published once the submission is live.
<div align="center">

# KopSystem for AutoCAD

**Automated ISO 5457 Title Block Generator • 100% Offline AI Scale Detection • Interactive Sheet Editor • Multi-Sheet Batch AutoPlot**

![AutoCAD](https://img.shields.io/badge/AutoCAD-2015%20--%202027-E51937?style=for-the-badge&logo=autodesk&logoColor=white)
![Platform](https://img.shields.io/badge/Windows-64--bit-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Offline](https://img.shields.io/badge/Mode-100%25%20Offline-2EA44F?style=for-the-badge)
![Release](https://img.shields.io/badge/Release-v1.0.0-blue?style=for-the-badge)

[**Download Latest Release**](https://github.com/dimasisstdev-extn/KopSystem_EXTN/releases/latest) • [**Tutorials**](#tutorials--walkthrough) • [**Commands**](#command-reference) • [**Installation**](#installation) • [**Report a Bug**](https://github.com/dimasisstdev-extn/KopSystem_EXTN/issues)

</div>

---

## Overview

**KopSystem** (by **DimAsisst**) streamlines title block drafting, legacy drawing cleanup, and multi-sheet plotting inside AutoCAD ModelSpace—completely **100% offline** with no external accounts or cloud uploads.

- **Standardized Drafting:** Build ISO 5457 sheets (`A0`–`A4`) in `MM`, `CM`, or `M` with native AutoCAD Tables and dynamic scale text.
- **Offline Smart Detection:** Embedded encrypted ONNX model + geometric cell analysis detects drawing scales on legacy title blocks locally.
- **Fast Editing:** 1-click full selection and double-click rescaling/template swapping directly on any red KopSystem border.
- **Batch Plotting:** Auto-orders all sheets and exports to merged PDF, per-sheet PDFs, custom PDF groups, PNG/JPG, or a physical printer.

---

## Tutorials & Walkthrough

### 1. Generate an ISO 5457 Title Block (`DRAWTB`)

Create a standardized title block from scratch, wrap an existing drawing automatically, or insert a custom `.dwg` template.

1. Click **Draw Title Block** on the **KopSystem** Ribbon tab or type `DRAWTB` in the command line.
2. Choose your **Paper Size** (`A0`–`A4`), **Orientation** (Landscape/Portrait), **Units** (`MM`/`CM`/`M`), **Border Style**, and **Title Block Zone**.
3. Pick your placement mode:
   - **Blank Sheet:** Click an insertion point in ModelSpace.
   - **Around Selection:** Select your drawing geometry—KopSystem suggests the best scale and centers the frame automatically.
4. *(Optional)* Save your layout as a reusable **JSON preset** or custom **`.dwg` template**.

<p align="center">
  <img src="docs/images/drawtb-demo.gif" alt="KopSystem DRAWTB Tutorial" width="850" />
</p>

---

### 2. Offline Scale Detection for Legacy Title Blocks (`DETECTTB`)

Convert existing/legacy title blocks into smart KopSystem sheets in a single batch selection—without an internet connection.

1. Run `DETECTTB` from the Ribbon or command line.
2. Select one or multiple legacy title blocks in ModelSpace and press **Enter**.
3. KopSystem runs local geometric cell analysis combined with its embedded ONNX model to detect each sheet's scale automatically.
4. Messy outer borders are replaced with a unified red **`KopSystem_Outline`** border, and all frames, tables, and text are bound together.

> **Note:** On the first run in an AutoCAD session, loading the local ONNX model into memory takes a few seconds. All subsequent detections run immediately.

<p align="center">
  <img src="docs/images/detecttb-demo.gif" alt="KopSystem DETECTTB Tutorial" width="850" />
</p>

---

### 3. Multi-Sheet Batch Plotting (`AUTOPLOT`)

Plot all detected or generated KopSystem sheets at once in the exact reading order.

1. Ensure your sheets have active red **`KopSystem_Outline`** borders (created via `DRAWTB`, `DETECTTB`, or `WRAPTB`).
2. Run `AUTOPLOT` from the Ribbon or command line.
3. Review the auto-detected sheet list (ordered **top-to-bottom, left-to-right**) using the built-in wireframe preview.
4. Filter or organize sheets if needed, select your output format (**Single Merged PDF**, **Individual PDFs**, **Custom PDF Groups**, **PNG/JPG**, or **Physical Printer**), and click **Plot**.

<p align="center">
  <img src="docs/images/autoplot-ui.gif" alt="KopSystem AUTOPLOT Tutorial" width="850" />
</p>

---

### Quick Tips: `WRAPTB` & Double-Click Sheet Editor

- **Borderless Drawings (`WRAPTB`):** Have a drawing or title block without an outer frame? Run `WRAPTB` and choose **Scale-Exact**, **1:1 Sheet-Exact**, or **Tight Proportional** to wrap it in an ISO paper border ready for `AUTOPLOT`.
- **1-Click & Double-Click Editing:** Single-click any red `KopSystem_Outline` border to select the entire bound title block. **Double-click** it to rescale, change paper size/units, save as a `.dwg` template, or swap layouts while optionally preserving existing text.
- **Manual Adjustments:** Use `BINDTB` or `UNBINDTB` anytime to attach or detach specific entities from a sheet border.

---

## Command Reference

| Command | Description |
| :--- | :--- |
| `DRAWTB` | Generate a new ISO 5457 title block (Blank or around Selection) or insert a saved `.dwg` template |
| `DETECTTB` | Batch-scan legacy title blocks to detect scales 100% offline and bind elements automatically |
| `WRAPTB` | Wrap a borderless title block or drawing region with an exact ISO paper border |
| `BINDTB` | Manually attach entities to a KopSystem title block border |
| `UNBINDTB` | Manually detach entities from a KopSystem title block border |
| `AUTOPLOT` | Preview, filter, group, and batch plot detected sheets to PDF, PNG, JPG, or printer |

---

## System Requirements

- **Supported AutoCAD Versions:** Autodesk AutoCAD 2015 – 2027 (64-bit Windows)
- **Prerequisites (AutoCAD 2015–2024):**
  - [.NET Framework 4.8](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48) *(pre-installed on Windows 10/11)*
  - [Microsoft Visual C++ 2015–2022 Redistributable (x64)](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)

---

## Installation

1. Close AutoCAD completely.
2. Go to the **[Releases](https://github.com/dimasisstdev-extn/KopSystem_EXTN/releases/latest)** page and download **`KopSystem-v1.0.0-AutoCAD-Win64.zip`** under **Assets** *(do not download the auto-generated "Source code" files)*.
3. *(Important)* Right-click the downloaded `.zip` → **Properties** → check **Unblock** (if shown) → click **OK**.
4. Extract the `KopSystem.bundle` folder into:
   ```text
   C:\ProgramData\Autodesk\ApplicationPlugins\
   ```
5. Restart AutoCAD. KopSystem loads automatically and adds the **KopSystem** tab to the Ribbon.

### Uninstallation
Close AutoCAD and remove `KopSystem.bundle` from `C:\ProgramData\Autodesk\ApplicationPlugins\` (or uninstall via **Windows Settings → Apps** if installed using the Autodesk App Store installer).

> Your custom JSON presets and `.dwg` templates are stored in `%AppData%\KopSystem\` and stay safe across updates or reinstallations.

---

## Support & License

- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/dimasisstdev-extn/KopSystem_EXTN/issues)
- **Email Support:** `dimasisst.dev@gmail.com`
- **License:** Copyright © 2026 **DimAsisst**. All Rights Reserved. Closed-source proprietary software—see [LICENSE](LICENSE) for full terms.
