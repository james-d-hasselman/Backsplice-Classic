# Backsplice

## Contents

- [1. Introduction](#1-introduction)
  - [1.1 Quality Goals](#11-quality-goals)
- [2. Constraints](#2-constraints)
- [3. Context and Scope](#3-context-and-scope)
- [4. Solution Strategy](#4-solution-strategy)
- [5. Building Block View](#5-building-block-view)
- [6. Runtime View](#6-runtime-view)
  - [6.1 Create Paperwork](#61-create-paperwork)
  - [6.2 Print Paperwork](#62-print-paperwork)
  - [6.3 Find Scout](#63-find-scout)
  - [6.4 Drop Program](#64-drop-program)
  - [6.5 Add Program](#65-add-program)
- [7 Deployment View](#7-deployment-view)
  - [7.1 Infrastructure](#71-infrastructure)
  - [7.2 Installation](#72-installation)
  - [7.3 Build and Release](#73-build-and-release)
  - [7.4 Requirements on the Computer](#74-requirements-on-the-computer)
- [8 Cross-cutting Concepts](#8-cross-cutting-concepts)
  - [8.1 File System as the Data Store](#81-file-system-as-the-data-store)
  - [8.2 Spreadsheet Access](#82-spreadsheet-access)
  - [8.3 Doubleknot Roster Format](#83-doubleknot-roster-format)
  - [8.4 Paperwork Files](#84-paperwork-files)
  - [8.5 Domain Concepts and Identity](#85-domain-concepts-and-identity)
  - [8.6 Ordering](#86-ordering)
  - [8.7 Configuration](#87-configuration)
  - [8.8 User Interface Conventions](#88-user-interface-conventions)
  - [8.9 Long-Running Work](#89-long-running-work)
  - [8.10 Error Handling](#810-error-handling)
- [9 Architecture Decisions](#9-architecture-decisions)
  - [9.1 Use Existing Excel Paperwork Templates](#91-use-existing-excel-paperwork-templates)
  - [9.2 Store Data as Files, Without a Database](#92-store-data-as-files-without-a-database)
  - [9.3 Use the OpenXML SDK for Spreadsheet Files](#93-use-the-openxml-sdk-for-spreadsheet-files)
  - [9.4 Use the Weekly Doubleknot Export as Input](#94-use-the-weekly-doubleknot-export-as-input)
  - [9.5 Build a Single-User Windows Desktop Application](#95-build-a-single-user-windows-desktop-application)
  - [9.6 Partition Stored Data by Year](#96-partition-stored-data-by-year)
  - [9.7 Fall Back When a Program Has No Template](#97-fall-back-when-a-program-has-no-template)
  - [9.8 Later Decisions](#98-later-decisions)
- [10 Quality Requirements](#10-quality-requirements)
  - [10.1 Implicit Goals of the Current Design](#101-implicit-goals-of-the-current-design)
  - [10.2 Quality Scenarios for the Redesign](#102-quality-scenarios-for-the-redesign)
- [11 Risks and Technical Debt](#11-risks-and-technical-debt)
  - [11.1 Risks](#111-risks)
  - [11.2 Technical Debt](#112-technical-debt)
- [12 Glossary](#12-glossary)

## 1. Introduction

[↑ Contents](#contents)

*Note: This document was produced post-hoc from a combination of memory,
reading the code, and using other information from the Git repository. This
document serves as a foundation from which to make improvements to the design.
As such, some sections of the document -- particularly section [6](#6-runtime-view) -- are
intentionally excessively detailed.*

Backsplice is a software program intended for use in Boy Scout camps that use
Doubleknot to register scouts for merit badge courses. Backsplice processes the
output from Doubleknot to create rosters for each merit badge course.
Instructors can use the rosters to track the progress of each scout throughout
the week.

### 1.1 Quality Goals

[↑ Contents](#contents)

The overall goal of the redesign is for Backsplice to be easy to maintain and
change. These goals guide later decisions. The current design was not built to
meet them; the goals it was built to achieve are in section
[10.1](#101-implicit-goals-of-the-current-design). Each goal below has a
scenario in section [10.2](#102-quality-scenarios-for-the-redesign).

| Priority | Quality goal |
| --- | --- |
| 1 | Every feature is covered by automated tests. The tests cover everything around the external services, not the real implementations of those services. |
| 2 | The implementations of external services, such as printing and reading and writing paperwork, are easy to swap out. |
| 3 | The user interface is easy to swap out for a new one. |

## 2. Constraints

[↑ Contents](#contents)

- Must run on Windows

## 3. Context and Scope

[↑ Contents](#contents)

```mermaid
C4Context
  title System Context diagram for Backsplice

  Person(ProgramDirector, "Program Director", "The camp program director")
  System_Boundary(BackspliceSystem, "Backsplice") {
    System(Backsplice, "Backsplice", "Allows program directors to create and 
    manage program paperwork")
  }
  System(Excel, "MicrosoftExcel", "Proprietary spreadsheet program")

  Rel(ProgramDirector, Backsplice, "Uses")
  Rel(Backsplice, Excel, "Print out paperwork")
```

## 4. Solution Strategy

[↑ Contents](#contents)

Implement Backsplice in C# .NET. The .NET platform is a Microsoft product and
makes it easy to integrate with other Microsoft products such as Excel. Using
Excel via COM interop makes it easy to print out the paperwork spreadsheets
which is a key feature of Backsplice.

## 5. Building Block View

[↑ Contents](#contents)

```mermaid
---
  config:
    class:
      hideEmptyMembersBox: true
    layout: elk
---
classDiagram
  namespace Backsplice {
    class BackspliceMain {
      <<UI>>
    }
    class CreatePaperwork {
      <<UI>>
    }
    class PrintPaperwork {
      <<UI>>
    }
    class FindScout {
      <<UI>>
    }
    class DropAdd {
      <<UI>>
    }
    class AddScout {
      <<UI>>
    }
    class Preferences {
      <<UI>>
    }
    class DoubleKnotRoster
    class ProgramPaperwork
    class ExcelSpreadsheet
    class Scout
    class ScoutList
    class CampProgram
    class Settings {
      <<Configuration>>
    }
  }
  class MicrosoftExcel{
    <<Application>>
  }
  class Printer{
    <<Device>>
  }
  class OpenXmlSDK {
    <<Library>>
  }
  class ProgramDirector {
    <<User>>
  }
  ProgramDirector ..> BackspliceMain
  BackspliceMain ..> CreatePaperwork
  BackspliceMain ..> PrintPaperwork
  BackspliceMain ..> FindScout
  BackspliceMain ..> DropAdd
  BackspliceMain ..> Preferences
  BackspliceMain ..> DoubleKnotRoster : FindScout()
  BackspliceMain ..> CampProgram
  BackspliceMain ..> Settings
  CreatePaperwork ..> DoubleKnotRoster
  CreatePaperwork ..> ScoutList
  CreatePaperwork ..> Scout
  CreatePaperwork ..> ProgramPaperwork
  CreatePaperwork ..> ExcelSpreadsheet
  PrintPaperwork ..> MicrosoftExcel : Print
  FindScout ..> BackspliceMain : FindScout()
  FindScout ..> DropAdd
  FindScout ..> CampProgram
  DropAdd ..> BackspliceMain : FindScout()
  DropAdd ..> DoubleKnotRoster
  DropAdd ..> ProgramPaperwork
  DropAdd ..> ExcelSpreadsheet
  DropAdd ..> AddScout
  DropAdd ..> CampProgram
  AddScout ..> DoubleKnotRoster
  AddScout ..> ProgramPaperwork
  AddScout ..> ExcelSpreadsheet
  AddScout ..> Settings
  Preferences ..> Settings
  ScoutList ..> Scout
  ScoutList ..> BackspliceMain : sort settings
  DoubleKnotRoster ..> OpenXmlSDK
  ProgramPaperwork ..> OpenXmlSDK
  ExcelSpreadsheet ..> OpenXmlSDK
  MicrosoftExcel ..> Printer : Print
```

- **BackspliceMain** is the main screen of Backsplice. The user reaches all
  functionality through this screen. It also provides the application's
  settings, through static properties, and the scout search used by Find Scout
  and Drop/Add ([6.3.1](#631-search-roster-for-scout)).
- **CreatePaperwork, PrintPaperwork, FindScout, DropAdd, AddScout, and
  Preferences** are the dialogs for each feature. Each implements its feature
  directly, including its file handling and business rules ([8.8](#88-user-interface-conventions)).
- **DoubleKnotRoster, ProgramPaperwork, and ExcelSpreadsheet** read and write
  the roster copy, filled paperwork templates, and plain spreadsheets with the
  OpenXML SDK ([8.2](#82-spreadsheet-access)). They hide how values are stored and parsed in the files,
  but callers address the data by row and sheet ([8.2](#82-spreadsheet-access), [8.3](#83-doubleknot-roster-format)).
- **Scout, ScoutList, and CampProgram** hold scouts and registrations while a
  feature works with them ([8.5](#85-domain-concepts-and-identity)). ScoutList sorts itself according to the sort
  settings ([8.6](#86-ordering)).
- **Settings** is the .NET application settings class, read mostly through
  BackspliceMain and changed in Preferences ([8.7](#87-configuration)).
- **Microsoft Excel** is used through COM Interop to print paperwork ([8.2](#82-spreadsheet-access), 
  [9.3](#93-use-the-openxml-sdk-for-spreadsheet-files)).

## 6. Runtime View

[↑ Contents](#contents)

This section describes the runtime view of each feature of Backsplice.

The scenarios below follow the intended weekly workflow: the program director
exports the week's registrations from Doubleknot, paperwork is created from
the export ([6.1](#61-create-paperwork)), registrations are corrected with Drop and Add ([6.4](#64-drop-program), [6.5](#65-add-program)),
and the paperwork is printed ([6.2](#62-print-paperwork)). Find Scout ([6.3](#63-find-scout)) can be used at any point
after paperwork is created. Backsplice does not enforce this order.

### 6.1 Create Paperwork

[↑ Contents](#contents)

The diagrams in this section show the classes and method calls that implement
the create paperwork feature from the perspective of the CreatePaperwork class
that coordinates the process. With the exception of three private methods of
the CreatePaperwork class: fillRegularTemplate, fillDefaultTemplate, and
fillExcelSpreadsheet, which are included for readbility, most of the
unimportant details have been suppressed.

The diagram below is the top level method that drives the entire process.

```mermaid
sequenceDiagram
  autonumber
  participant CreatePaperwork as :CreatePaperwork<br/>(bgwCreate_DoWork)
  participant ProgressBar
  activate CreatePaperwork
  Note over CreatePaperwork: Copy roster to Week N folder<br/>
  
  create participant DoubleKnotRoster as :DoubleKnotRoster
  CreatePaperwork->>DoubleKnotRoster: new(rosterCopyPath, false)
  CreatePaperwork->>DoubleKnotRoster: Sort()
  CreatePaperwork->>DoubleKnotRoster: Dispose()
  CreatePaperwork->>DoubleKnotRoster: new(rosterCopyPath, true)
  CreatePaperwork->>DoubleKnotRoster: Rows
  DoubleKnotRoster-->>CreatePaperwork: rowCount
  CreatePaperwork->>ProgressBar: SetProgressBarMaximum(rowCount)
  Note over CreatePaperwork: row = DoubleKnotRoster.StartRow

  loop [row <= Rows] one iteration per program/period group
    CreatePaperwork->>DoubleKnotRoster: extractProgram(row)
    DoubleKnotRoster-->>CreatePaperwork: program
    alt [program contains "Summer Camp Week"]
      Note over CreatePaperwork: row++
      CreatePaperwork->>ProgressBar: ProgressBarStep()
    else [otherwise]
      CreatePaperwork->>DoubleKnotRoster: extractPeriod(row)
      DoubleKnotRoster-->>CreatePaperwork: period
      create participant ScoutList as :ScoutList
      CreatePaperwork->>ScoutList: new()
      CreatePaperwork->>DoubleKnotRoster: extractName(row)
      DoubleKnotRoster-->>CreatePaperwork: name
      CreatePaperwork->>DoubleKnotRoster: extractTroopNumber(row)
      DoubleKnotRoster-->>CreatePaperwork: troop
      create participant Scout as :Scout
      CreatePaperwork->>Scout: new(name, troop)
      CreatePaperwork->>ScoutList: Add(scout)

      opt [row + 1 <= Rows - 1]
        Note over CreatePaperwork: row++
        CreatePaperwork->>DoubleKnotRoster: extractProgram(row)
        DoubleKnotRoster-->>CreatePaperwork: nextProgram
        CreatePaperwork->>DoubleKnotRoster: extractPeriod(row)
        DoubleKnotRoster-->>CreatePaperwork: nextPeriod
        loop [nextProgram == program and nextPeriod == period]
          CreatePaperwork->>DoubleKnotRoster: extractName(row)
          DoubleKnotRoster-->>CreatePaperwork: name
          CreatePaperwork->>DoubleKnotRoster: extractTroopNumber(row)
          DoubleKnotRoster-->>CreatePaperwork: troop
          CreatePaperwork->>Scout: new(name, troop)
          CreatePaperwork->>ScoutList: Add(scout)
          Note over CreatePaperwork: row++
          opt [row < Rows]
            CreatePaperwork->>DoubleKnotRoster: extractProgram(row)
            DoubleKnotRoster-->>CreatePaperwork: nextProgram
            CreatePaperwork->>DoubleKnotRoster: extractPeriod(row)
            DoubleKnotRoster-->>CreatePaperwork: nextPeriod
          end
        end
      end

      Note over CreatePaperwork: Remove duplicates: copy to array,<br/>Enumerable.Distinct, rebuild ScoutList
      loop [each removed duplicate]
        CreatePaperwork->>ProgressBar: ProgressBarStep()
      end
      opt [SortScouts]
        CreatePaperwork->>ScoutList: Sort()
      end

      alt [MakePaperwork and template exists]
        CreatePaperwork->>CreatePaperwork: fillRegularTemplate(roster, scouts, template, program, period)
      else [MakePaperwork, no template, NoTemplate = 1]
        loop [intNumberOfScouts times]
          CreatePaperwork->>ProgressBar: ProgressBarStep()
        end
      else [MakePaperwork, no template, NoTemplate = 2]
        CreatePaperwork->>CreatePaperwork: fillDefaultTemplate(roster, scouts, "Default Blank.xlsx", program, period)
      else [NoTemplate = 3, or not MakePaperwork]
        CreatePaperwork->>CreatePaperwork: fillExcelSpreadsheet(roster, scouts, program, period)
      end
    end
  end

  CreatePaperwork->>DoubleKnotRoster: Dispose()
  deactivate CreatePaperwork
```

#### 6.1.1 Fill Regular Template

The diagram below shows the flow when there exists a paperwork template for the
given program. The roster parameter is passed in but not used.

```mermaid
sequenceDiagram
  autonumber
  participant CreatePaperwork as :CreatePaperwork
  participant Scout as :Scout
  participant ProgressBar
  activate CreatePaperwork
  Note over CreatePaperwork: fillRegularTemplate(roster, scouts, templateFile, program, period)
  Note over CreatePaperwork: dir = SaveDirectory\Week N\{program}, created if missing<br/>file = dir\{program lowercase}_{period}.xlsx<br/>File.Copy(templateFile, file, overwrite)

  create participant ProgramPaperwork as :ProgramPaperwork
  CreatePaperwork->>ProgramPaperwork: new(file, false)
  CreatePaperwork->>ProgramPaperwork: SetWeek(week)
  CreatePaperwork->>ProgramPaperwork: SetPeriod(period)
  Note over CreatePaperwork: extraSheets = Ceiling(scouts.Count / SheetSize) - 1
  CreatePaperwork->>ProgramPaperwork: AddSheets(extraSheets)
  Note over CreatePaperwork: sheet = 0, scoutsAdded = 0

  loop [each scout in scouts]
    CreatePaperwork->>Scout: GetName()
    Scout-->>CreatePaperwork: name
    CreatePaperwork->>Scout: GetTroopString()
    Scout-->>CreatePaperwork: troop
    CreatePaperwork->>ProgramPaperwork: SetName(StartRow + scoutsAdded, name)
    CreatePaperwork->>ProgramPaperwork: SetTroop(StartRow + scoutsAdded, troop)
    Note over CreatePaperwork: scoutsAdded++
    opt [scoutsAdded == 19 and scoutsAdded < scouts.Count]
      Note over CreatePaperwork: sheet++
      CreatePaperwork->>ProgramPaperwork: SelectSheet(sheet)
      Note over CreatePaperwork: scoutsAdded = 0
    end
    CreatePaperwork->>ProgressBar: ProgressBarStep()
  end

  CreatePaperwork->>ProgramPaperwork: Dispose()
  deactivate CreatePaperwork
```

#### 6.1.2 Fill Default Template

The diagram below shows the flow when no template exists for the program and
the default blank template is used. The blank template is filled exactly like a
regular template (see [6.1.1](#611-fill-regular-template)), then the saved workbook is reopened to write the
program name.

```mermaid
sequenceDiagram
  autonumber
  participant CreatePaperwork as :CreatePaperwork
  activate CreatePaperwork
  Note over CreatePaperwork: fillDefaultTemplate(roster, scouts, "Default Blank.xlsx", program, period)
  CreatePaperwork->>CreatePaperwork: fillRegularTemplate(roster, scouts, templateFile, program, period)
  Note over CreatePaperwork: file = SaveDirectory\Week N\{program}\{program lowercase}_{period}.xlsx

  create participant ProgramPaperwork as :ProgramPaperwork
  CreatePaperwork->>ProgramPaperwork: new(file, false)
  CreatePaperwork->>ProgramPaperwork: SetProgramName(program)
  CreatePaperwork->>ProgramPaperwork: Dispose()
  deactivate CreatePaperwork
```

#### 6.1.3 Fill Excel Spreadsheet

The diagram below shows the flow when Backsplice has been configured to produce
simple lists instead of paperwork, or when Backsplice has been configured to
produce a simple list when no template exists for a program instead of filling
the blank template. The roster parameter is passed in but not used.

```mermaid
sequenceDiagram
  autonumber
  participant CreatePaperwork as :CreatePaperwork
  participant Scout as :Scout
  participant ProgressBar
  activate CreatePaperwork
  Note over CreatePaperwork: fillExcelSpreadsheet(roster, scouts, program, period)
  Note over CreatePaperwork: dir = SaveDirectory\Week N\{program}, created if missing<br/>file = dir\{program lowercase}_{period}.xlsx

  create participant ExcelSpreadsheet as :ExcelSpreadsheet
  CreatePaperwork->>ExcelSpreadsheet: new(file, false)
  CreatePaperwork->>ExcelSpreadsheet: SetPeriod(period)
  CreatePaperwork->>ExcelSpreadsheet: SetProgram(program)
  Note over CreatePaperwork: scoutsAdded = 0

  loop [each scout in scouts]
    CreatePaperwork->>Scout: GetName()
    Scout-->>CreatePaperwork: name
    CreatePaperwork->>Scout: GetTroopString()
    Scout-->>CreatePaperwork: troop
    CreatePaperwork->>ExcelSpreadsheet: SetName(StartRow + scoutsAdded, name)
    CreatePaperwork->>ExcelSpreadsheet: SetTroop(StartRow + scoutsAdded, troop)
    Note over CreatePaperwork: scoutsAdded++
    CreatePaperwork->>ProgressBar: ProgressBarStep()
  end

  CreatePaperwork->>ExcelSpreadsheet: Dispose()
  deactivate CreatePaperwork
```

### 6.2 Print Paperwork

[↑ Contents](#contents)

The diagram below shows the flow when the user clicks Print (button or menu).
Printing runs synchronously on the UI thread. The user's choices of week,
program, and period are read from the form's combo boxes, and the program list
for the "All" cases is taken from the items in the program combo box. Paperwork
files are found by listing the week's folders and filtering on file name.

```mermaid
sequenceDiagram
  autonumber
  participant PrintPaperwork as :PrintPaperwork
  participant PrintDialog as pdPrintDialog
  participant cboMeritBadge
  participant Directory as System.IO.Directory
  participant MessageBox
  activate PrintPaperwork
  Note over PrintPaperwork: OnPrint() from btnPrint_Click or mnuPrint_Click

  PrintPaperwork->>PrintDialog: ShowDialog()
  PrintDialog-->>PrintPaperwork: result

  opt [result == OK]
    Note over PrintPaperwork: Cursor = WaitCursor
    create participant Excel as :Excel.Application
    PrintPaperwork->>Excel: new()
    PrintPaperwork->>PrintDialog: PrinterSettings.PrinterName
    PrintDialog-->>PrintPaperwork: printer (stored in field strPrinter)
    PrintPaperwork->>Excel: DisplayAlerts = false
    Note over PrintPaperwork: week = cboWeek.Text, program = cboMeritBadge.Text,<br/>period = cboPeriod.Text, year = current year

    alt [program == "All" and period == "All"]
      PrintPaperwork->>cboMeritBadge: Items.CopyTo(programs)
      loop [each program in programs]
        opt [program != "All"]
          PrintPaperwork->>Directory: GetFiles(SaveDirectory\Week N\\{program})
          Directory-->>PrintPaperwork: files
          loop [each file in files]
            opt [extension is .xls or .xlsx and path contains "_"]
              PrintPaperwork->>PrintPaperwork: PrintExcelFile(file)
            end
          end
        end
      end

    else [program != "All" and period == "All"]
      PrintPaperwork->>Directory: GetFiles(SaveDirectory\Week N\{program})
      Directory-->>PrintPaperwork: files
      loop [each file in files]
        opt [extension is .xls or .xlsx and path contains "_"]
          PrintPaperwork->>PrintPaperwork: PrintExcelFile(file)
        end
      end

    else [program == "All" and period != "All"]
      PrintPaperwork->>cboMeritBadge: Items.CopyTo(programs)
      loop [each program in programs, index i]
        opt [program != "All"]
          PrintPaperwork->>Directory: GetFiles(SaveDirectory\Week N\{program}, "{period}*")
          Directory-->>PrintPaperwork: files
          loop [each file in files, index j]
            opt [files[i] extension is .xls or .xlsx and files[i] contains "_"]
              PrintPaperwork->>PrintPaperwork: PrintExcelFile(files[i])
            end
          end
        end
      end

    else [program != "All" and period != "All"]
      PrintPaperwork->>Directory: GetFiles(SaveDirectory\Week N\{program}, "{program lowercase}_{period}*")
      Directory-->>PrintPaperwork: files
      loop [each file in files]
        opt [extension is .xls or .xlsx and path contains "_"]
          PrintPaperwork->>PrintPaperwork: PrintExcelFile(file)
        end
      end

    else [otherwise]
      PrintPaperwork->>MessageBox: Show("Unexpected condition!")
      Note over PrintPaperwork: Cursor = Default
    end

    PrintPaperwork->>Excel: Quit()
    PrintPaperwork->>Excel: Marshal.ReleaseComObject()
    PrintPaperwork->>MessageBox: Show("The print operation is complete.")
    Note over PrintPaperwork: Cursor = Default
  end

  Note over PrintPaperwork: btnClose.Focus()
  deactivate PrintPaperwork
```

#### 6.2.1 Print Excel File

The diagram below shows how a single paperwork file is printed. The Excel
application and the printer name are not passed in. They are read from fields
that OnPrint set before the first call.

```mermaid
sequenceDiagram
  autonumber
  participant PrintPaperwork as :PrintPaperwork
  participant Excel as :Excel.Application
  participant Workbooks as :Workbooks
  activate PrintPaperwork
  Note over PrintPaperwork: PrintExcelFile(file)

  PrintPaperwork->>Excel: Workbooks
  Excel-->>PrintPaperwork: workbooks
  PrintPaperwork->>Workbooks: Open(file, Missing, readOnly = true)
  create participant Workbook as :Workbook
  Workbooks->>Workbook: open
  Workbooks-->>PrintPaperwork: workbook
  PrintPaperwork->>Workbook: PrintOutEx(..., preview = false, printer = strPrinter, printToFile = false, collate = false, ..., ignorePrintAreas = true)
  PrintPaperwork->>Workbook: Close(saveChanges = false)
  PrintPaperwork->>Workbook: Marshal.ReleaseComObject()
  PrintPaperwork->>Workbooks: Marshal.ReleaseComObject()
  deactivate PrintPaperwork
```

### 6.3 Find Scout

[↑ Contents](#contents)

The diagram below shows the flow when the user searches for a scout. OnFind
runs on the UI thread from the Find button or menu item, and again after the
Drop/Add dialog closes. The search itself is delegated to the static method
BackspliceMain.FindScout (see [6.3.1](#631-search-roster-for-scout)), and the results are shown in the
dgvMeritBadges grid.

```mermaid
sequenceDiagram
  autonumber
  participant FindScout as :FindScout
  participant BackspliceMain as BackspliceMain<br/>(static)
  participant CampProgram as :CampProgram
  participant Grid as dgvMeritBadges
  participant MessageBox
  activate FindScout
  Note over FindScout: OnFind() from btnFind_Click, mnuFind_Click,<br/>or OnDropAdd after the DropAdd dialog closes

  Note over FindScout: Clear scout week, name, and troop labels<br/>Disable Drop/Add button and menu item
  FindScout->>Grid: Rows.Clear()
  Note over FindScout: results.Clear()<br/>week = cboWeek.Text, first = txtFirstName.Text, last = txtLastName.Text<br/>Cursor = WaitCursor

  FindScout->>BackspliceMain: FindScout(week, first, last, out troop)
  BackspliceMain-->>FindScout: results, troop
  Note over FindScout: results is null when the week's roster was not found (see 6.3.1).<br/>results.Count is evaluated without a null check.

  alt [results.Count > 0]
    loop [each program in results]
      FindScout->>CampProgram: Name
      CampProgram-->>FindScout: name
      FindScout->>CampProgram: Period
      CampProgram-->>FindScout: period
      FindScout->>Grid: Rows.Add([name, period])
    end
    Note over FindScout: Labels = week, "first last", troop<br/>Enable Drop/Add button and menu item<br/>Cursor = Default
  else [otherwise]
    FindScout->>MessageBox: Show("Scout "first last" was not found. Did you select the correct week?")
    Note over FindScout: Cursor = Default
  end
  deactivate FindScout
```

#### 6.3.1 Search Roster for Scout

The diagram below shows how BackspliceMain.FindScout searches the week's copy of
the Doubleknot roster. The roster is located by file name in the week's folder,
following the naming used when paperwork is created (see [6.1](#61-create-paperwork)). Each matching
roster row becomes a CampProgram, which is inserted into the results in period
order: "All" periods first, numbered periods in ascending order, and anything
else at the end. The troop number is taken from the first matching row.
Duplicate registrations are then removed, keeping the first of each, so the
period order is preserved. If the roster cannot be found, the method shows a
message box and returns null.

```mermaid
sequenceDiagram
  autonumber
  participant BackspliceMain as BackspliceMain<br/>(static)
  participant Directory as System.IO.Directory
  participant Results as results : List<CampProgram>
  participant MessageBox
  activate BackspliceMain
  Note over BackspliceMain: FindScout(week, first, last, out troop)<br/>results = new list, troop = null<br/>dir = SaveDirectory\Week N

  BackspliceMain->>Directory: Exists(dir)
  Directory-->>BackspliceMain: exists
  opt [exists]
    BackspliceMain->>Directory: GetFiles(dir, "Week N*")
    Directory-->>BackspliceMain: files
  end

  alt [exists and files is not empty]
    Note over BackspliceMain: rosterPath = files[0]
    create participant DoubleKnotRoster as :DoubleKnotRoster
    BackspliceMain->>DoubleKnotRoster: new(rosterPath, true)
    BackspliceMain->>DoubleKnotRoster: Rows
    DoubleKnotRoster-->>BackspliceMain: rowCount

    loop [i = StartRow to Rows]
      BackspliceMain->>DoubleKnotRoster: extractProgram(i)
      DoubleKnotRoster-->>BackspliceMain: program
      opt [program does not contain "Summer Camp Week"]
        BackspliceMain->>DoubleKnotRoster: extractFirstName(i)
        DoubleKnotRoster-->>BackspliceMain: rosterFirst
        BackspliceMain->>DoubleKnotRoster: extractLastName(i)
        DoubleKnotRoster-->>BackspliceMain: rosterLast

        opt [first == rosterFirst and last == rosterLast]
          BackspliceMain->>DoubleKnotRoster: extractProgram(i)
          DoubleKnotRoster-->>BackspliceMain: program
          BackspliceMain->>DoubleKnotRoster: extractPeriod(i)
          DoubleKnotRoster-->>BackspliceMain: period
          BackspliceMain->>DoubleKnotRoster: extractPeriodNumber(i)
          DoubleKnotRoster-->>BackspliceMain: periodNumber
          create participant CampProgram as :CampProgram
          BackspliceMain->>CampProgram: new(program, period, periodNumber)

          alt [results.Count == 0]
            BackspliceMain->>Results: Add(newProgram)
            BackspliceMain->>DoubleKnotRoster: extractTroopNumber(i)
            DoubleKnotRoster-->>BackspliceMain: troop
          else [otherwise]
            BackspliceMain->>CampProgram: newProgram.Period
            CampProgram-->>BackspliceMain: newPeriod

            alt [newPeriod starts with "period" (ignoring case)]
              Note over BackspliceMain: index = 0, j = 0, stop = false
              loop [j < results.Count and not stop]
                BackspliceMain->>Results: [j]
                Results-->>BackspliceMain: oldProgram
                BackspliceMain->>CampProgram: oldProgram.Period
                CampProgram-->>BackspliceMain: oldPeriod
                alt [oldPeriod starts with "period"]
                  BackspliceMain->>CampProgram: oldProgram.PeriodNumber, newProgram.PeriodNumber
                  CampProgram-->>BackspliceMain: oldNumber, newNumber
                  alt [oldNumber < newNumber]
                    Note over BackspliceMain: index++
                  else [otherwise]
                    Note over BackspliceMain: stop = true
                  end
                  Note over BackspliceMain: j++
                else [oldPeriod starts with "all"]
                  Note over BackspliceMain: index++, j++
                else [oldPeriod starts with "late"]
                  Note over BackspliceMain: stop = true<br/>i++ (advances the roster row index)
                else [otherwise]
                  Note over BackspliceMain: stop = true
                end
              end
              BackspliceMain->>Results: Insert(index, newProgram)
            else [newPeriod starts with "all"]
              BackspliceMain->>Results: Insert(0, newProgram)
            else [otherwise]
              BackspliceMain->>Results: Insert(results.Count, newProgram)
            end

            BackspliceMain->>DoubleKnotRoster: extractProgram(i) (debug output)
            DoubleKnotRoster-->>BackspliceMain: program
          end
        end
      end
    end

    BackspliceMain->>DoubleKnotRoster: Dispose()
    Note over BackspliceMain: results = new list of Distinct(results)<br/>return results
  else [otherwise]
    BackspliceMain->>MessageBox: Show("The paperwork for Week N does not exist")
    Note over BackspliceMain: return null
  end
  deactivate BackspliceMain
```

### 6.4 Drop Program

[↑ Contents](#contents)

The diagram below shows the flow when the user drops the selected program for
the scout shown in the Drop/Add dialog. OnDrop runs on the UI thread from the
Drop button, the Drop menu item, or a double-click on a grid cell. The scout's
week, name, and troop are read back from the dialog's labels, and the program
and period from the selected grid row. The scout is removed from the week's
roster copy first (see [6.4.1](#641-delete-from-doubleknot-roster)), then from the program's paperwork file
(see [6.4.2](#642-delete-from-program-paperwork)).

```mermaid
sequenceDiagram
  autonumber
  participant DropAdd as :DropAdd
  participant Grid as dgvMeritBadges
  participant Directory as System.IO.Directory
  participant MessageBox
  activate DropAdd
  Note over DropAdd: OnDrop() from btnDrop_Click, mnuDrop_Click,<br/>or dgvMeritBadges_CellContentDoubleClick
  Note over DropAdd: Cursor = WaitCursor<br/>week = lblScoutWeek.Text<br/>first, last = lblScoutName.Text split on " " ([0], [1])<br/>troop = lblScoutTroop.Text

  DropAdd->>Grid: SelectedRows[0].Cells[0].Value
  Grid-->>DropAdd: program
  DropAdd->>Grid: SelectedRows[0].Cells[1].Value
  Grid-->>DropAdd: period
  Note over DropAdd: rosterDir = SaveDirectory\Week N

  DropAdd->>Directory: Exists(rosterDir)
  Directory-->>DropAdd: exists
  opt [exists]
    DropAdd->>Directory: GetFiles(rosterDir, "Week N*")
    Directory-->>DropAdd: rosterFiles
  end

  alt [exists and rosterFiles is not empty]
    DropAdd->>DropAdd: DeleteFromDoubleknotRoster(first, last, troop, program, period, rosterFiles[0])
    DropAdd->>Directory: Exists(rosterDir\{program})
    Directory-->>DropAdd: programDirExists
    opt [programDirExists]
      DropAdd->>Directory: GetFiles(rosterDir\{program}, "{program lowercase}_{period}*")
      Directory-->>DropAdd: paperworkFiles
    end
    alt [programDirExists and paperworkFiles is not empty]
      DropAdd->>DropAdd: DeleteFromProgramPaperwork(first, last, troop, paperworkFiles[0])
    else [otherwise]
      DropAdd->>MessageBox: Show("The paperwork for {program} does not exist")
    end
  else [otherwise]
    DropAdd->>MessageBox: Show("The paperwork for Week N does not exist")
  end
  Note over DropAdd: Cursor = Default
  deactivate DropAdd
```

#### 6.4.1 Delete from Doubleknot Roster

The diagram below shows how the scout's row for the dropped program is removed
from the week's copy of the Doubleknot roster. Every row is checked, and every
row matching all five values is removed. The row count is re-read each time
the loop condition is tested. After the roster is closed, the selected row is
removed from the dialog's grid.

```mermaid
sequenceDiagram
  autonumber
  participant DropAdd as :DropAdd
  participant Grid as dgvMeritBadges
  activate DropAdd
  Note over DropAdd: DeleteFromDoubleknotRoster(first, last, troop, program, period, rosterPath)

  create participant DoubleKnotRoster as :DoubleKnotRoster
  DropAdd->>DoubleKnotRoster: new(rosterPath, false)
  Note over DropAdd: i = DoubleKnotRoster.StartRow

  loop [i <= Rows]
    Note over DropAdd: Each value below is read only if all<br/>previous values matched (short-circuit &&)
    DropAdd->>DoubleKnotRoster: extractLastName(i)
    DoubleKnotRoster-->>DropAdd: rosterLast
    DropAdd->>DoubleKnotRoster: extractFirstName(i)
    DoubleKnotRoster-->>DropAdd: rosterFirst
    DropAdd->>DoubleKnotRoster: extractTroopNumber(i)
    DoubleKnotRoster-->>DropAdd: rosterTroop
    DropAdd->>DoubleKnotRoster: extractProgram(i)
    DoubleKnotRoster-->>DropAdd: rosterProgram
    DropAdd->>DoubleKnotRoster: extractPeriod(i)
    DoubleKnotRoster-->>DropAdd: rosterPeriod
    opt [last, first, troop, program, and period all match]
      DropAdd->>DoubleKnotRoster: extractLastName(i), extractProgram(i), extractPeriod(i) (debug output)
      DropAdd->>DoubleKnotRoster: RemoveRow(i)
    end
    Note over DropAdd: i++
  end

  DropAdd->>DoubleKnotRoster: Dispose()
  DropAdd->>Grid: Rows.Remove(SelectedRows[0])
  deactivate DropAdd
```

#### 6.4.2 Delete from Program Paperwork

The diagram below shows how the scout is removed from the program's paperwork
file. The file is either a filled paperwork template or a plain Excel
spreadsheet (see [6.1](#61-create-paperwork)), and the method checks which before opening it. The
search stops at the first row that matches. In a plain spreadsheet the name is
compared in "Last, First" form.

```mermaid
sequenceDiagram
  autonumber
  participant DropAdd as DropAdd<br/>(static method)
  participant PPStatic as ProgramPaperwork<br/>(static)
  activate DropAdd
  Note over DropAdd: DeleteFromProgramPaperwork(first, last, troop, path)

  DropAdd->>PPStatic: IsPaperworkSheet(path)
  PPStatic-->>DropAdd: isPaperwork

  alt [isPaperwork]
    create participant ProgramPaperwork as :ProgramPaperwork
    DropAdd->>ProgramPaperwork: new(path, false)
    Note over DropAdd: j = StartRow, sheet = 0, count = 0, found = false
    loop [not found and j < LastRow and sheet < NumberOfSheets]
      opt [count == SheetSize]
        Note over DropAdd: count = 0
        DropAdd->>ProgramPaperwork: SelectSheet(++count)
      end
      DropAdd->>ProgramPaperwork: GetLastName(j)
      ProgramPaperwork-->>DropAdd: sheetLast
      DropAdd->>ProgramPaperwork: GetFirstName(j)
      ProgramPaperwork-->>DropAdd: sheetFirst
      DropAdd->>ProgramPaperwork: GetTroop(j)
      ProgramPaperwork-->>DropAdd: sheetTroop
      opt [last, first, and troop all match]
        Note over DropAdd: found = true
        DropAdd->>ProgramPaperwork: RemoveRow(j)
      end
      Note over DropAdd: j++, count++
    end
    DropAdd->>ProgramPaperwork: Dispose()

  else [otherwise]
    create participant ExcelSpreadsheet as :ExcelSpreadsheet
    DropAdd->>ExcelSpreadsheet: new(path, false)
    Note over DropAdd: j = StartRow, found = false
    loop [not found and j <= LastRow]
      DropAdd->>ExcelSpreadsheet: GetName(j)
      ExcelSpreadsheet-->>DropAdd: sheetName
      DropAdd->>ExcelSpreadsheet: GetTroop(j)
      ExcelSpreadsheet-->>DropAdd: sheetTroop
      opt [sheetName == "last, first" and sheetTroop == troop]
        Note over DropAdd: found = true
        DropAdd->>ExcelSpreadsheet: RemoveRow(j)
      end
      Note over DropAdd: j++
    end
    DropAdd->>ExcelSpreadsheet: Dispose()
  end
  deactivate DropAdd
```

### 6.5 Add Program

[↑ Contents](#contents)

The diagram below shows the flow when the scout shown in the Drop/Add dialog
is added to a program. OnAdd runs on the UI thread from the Add button
or menu item. The scout's details are read back from the dialog's labels and
passed to the AddScout dialog, which performs the addition. When AddScout
closes, the Drop/Add dialog searches for the scout again to refresh its
display (see [6.5.1](#651-refresh-scout)).

```mermaid
sequenceDiagram
  autonumber
  participant DropAdd as :DropAdd
  activate DropAdd
  Note over DropAdd: OnAdd() from btnAdd_Click or mnuAdd_Click
  Note over DropAdd: week = lblScoutWeek.Text<br/>first, last = lblScoutName.Text trimmed, split on " " ([0], [1])<br/>troop = lblScoutTroop.Text<br/>Cursor = WaitCursor

  create participant AddScout as :AddScout
  DropAdd->>AddScout: new(week, first, last, troop)
  Note over DropAdd: Cursor = Default
  DropAdd->>AddScout: ShowDialog()
  AddScout-->>DropAdd: (dialog closed)

  DropAdd->>DropAdd: OnFind(week, first, last)
  deactivate DropAdd
```

#### 6.5.1 Refresh Scout

The diagram below shows the Drop/Add dialog's own search, used after AddScout
closes and when the user searches from within the Drop/Add dialog. It follows
the same flow as Find Scout (see [6.3](#63-find-scout)) and uses the same search
(BackspliceMain.FindScout, see [6.3.1](#631-search-roster-for-scout)). It differs in three ways: it takes the
week and name as parameters, it checks for a null result, and on success it
enables Add but leaves Drop disabled until a grid row is selected.

```mermaid
sequenceDiagram
  autonumber
  participant DropAdd as :DropAdd
  participant BackspliceMain as BackspliceMain<br/>(static)
  participant CampProgram as :CampProgram
  participant Grid as dgvMeritBadges
  participant MessageBox
  activate DropAdd
  Note over DropAdd: OnFind(week, first, last)<br/>from OnAdd, btnFind_Click, or mnuFind_Click
  Note over DropAdd: Cursor = WaitCursor<br/>Clear scout week, name, and troop labels<br/>Disable Drop and Add buttons and menu items
  DropAdd->>Grid: Rows.Clear()
  Note over DropAdd: results.Clear()

  DropAdd->>BackspliceMain: FindScout(week, first, last, out troop)
  BackspliceMain-->>DropAdd: results, troop

  alt [results is not null and results.Count > 0]
    loop [each program in results]
      DropAdd->>CampProgram: Name
      CampProgram-->>DropAdd: name
      DropAdd->>CampProgram: Period
      CampProgram-->>DropAdd: period
      DropAdd->>Grid: Rows.Add([name, period])
    end
    Note over DropAdd: Labels = week, "first last", troop<br/>Enable Add button and menu item<br/>Cursor = Default
  else [otherwise]
    DropAdd->>MessageBox: Show("Scout "first last" was not found. Did you select the correct week?")
    Note over DropAdd: Cursor = Default
  end
  deactivate DropAdd
```

#### 6.5.2 Load Available Programs

The diagram below shows how the AddScout dialog fills its program list when it
loads. It reads the week's roster copy in order and counts consecutive rows
with the same program and period, adding one grid row per group with the
number of registered scouts. Groups whose program contains "Summer Camp Week"
are skipped. The roster path found here is kept in a field and used later by
Add (see [6.5.3](#653-add-scout-to-program)).

```mermaid
sequenceDiagram
  autonumber
  participant AddScout as :AddScout
  participant Directory as System.IO.Directory
  participant Grid as dgvPrograms
  participant MessageBox
  activate AddScout
  Note over AddScout: AddScout_Load → ReadCourses()<br/>rosterDir = SaveDirectory\Week N (set in constructor)

  AddScout->>Directory: Exists(rosterDir)
  Directory-->>AddScout: exists
  opt [exists]
    AddScout->>Directory: GetFiles(rosterDir, "Week N*")
    Directory-->>AddScout: files
  end

  alt [exists and files is not empty]
    Note over AddScout: m_strRosterPath = files[0]
    create participant DoubleKnotRoster as :DoubleKnotRoster
    AddScout->>DoubleKnotRoster: new(m_strRosterPath, true)
    Note over AddScout: i = DoubleKnotRoster.StartRow
    AddScout->>DoubleKnotRoster: extractProgram(i)
    DoubleKnotRoster-->>AddScout: course
    AddScout->>DoubleKnotRoster: extractPeriod(i)
    DoubleKnotRoster-->>AddScout: period
    Note over AddScout: i++, count = 1

    loop [i < Rows]
      AddScout->>DoubleKnotRoster: extractProgram(i)
      DoubleKnotRoster-->>AddScout: nextCourse
      AddScout->>DoubleKnotRoster: extractPeriod(i)
      DoubleKnotRoster-->>AddScout: nextPeriod
      alt [nextCourse == course and nextPeriod == period]
        Note over AddScout: count++
      else [otherwise]
        opt [course does not contain "Summer Camp Week"]
          AddScout->>Grid: Rows.Add([course, period, count])
        end
        Note over AddScout: course = nextCourse, period = nextPeriod, count = 1
      end
      Note over AddScout: i++
    end

    AddScout->>DoubleKnotRoster: Dispose()
  else [otherwise]
    AddScout->>MessageBox: Show("The paperwork for Week N does not exist")
  end
  deactivate AddScout
```

#### 6.5.3 Add Scout to Program

The diagram below shows the flow when the user adds the scout to the selected
program, from the Add button or a double-click on a grid cell. The scout's
name and troop come from the values the Drop/Add dialog passed to the
constructor. The scout is inserted into the week's roster copy first, before
the first existing row in the same program and period whose last name sorts
at or after the scout's. The scout is then inserted into the program's
paperwork file, using one of two procedures depending on the file type
(see [6.5.4](#654-insert-into-paperwork-template) and [6.5.5](#655-insert-into-excel-spreadsheet)), and the dialog closes.

```mermaid
sequenceDiagram
  autonumber
  participant AddScout as :AddScout
  participant Grid as dgvPrograms
  participant Directory as System.IO.Directory
  participant PPStatic as ProgramPaperwork<br/>(static)
  participant MessageBox
  activate AddScout
  Note over AddScout: OnAdd() from btnAdd_Click or dgvPrograms_CellMouseDoubleClick
  Note over AddScout: Cursor = WaitCursor<br/>name = "last, first"

  AddScout->>Grid: SelectedRows[0].Cells[0].Value
  Grid-->>AddScout: program
  AddScout->>Grid: SelectedRows[0].Cells[1].Value
  Grid-->>AddScout: period

  create participant DoubleKnotRoster as :DoubleKnotRoster
  AddScout->>DoubleKnotRoster: new(m_strRosterPath, false)
  Note over AddScout: i = DoubleKnotRoster.StartRow, index = 0, inserted = false

  loop [i <= Rows and not inserted]
    AddScout->>DoubleKnotRoster: extractProgram(i)
    DoubleKnotRoster-->>AddScout: rosterProgram
    AddScout->>DoubleKnotRoster: extractPeriod(i) (only if program matched)
    DoubleKnotRoster-->>AddScout: rosterPeriod
    opt [rosterProgram == program and rosterPeriod == period]
      Note over AddScout: index = i
      AddScout->>DoubleKnotRoster: extractLastName(i)
      DoubleKnotRoster-->>AddScout: rosterLast
      opt [last.CompareTo(rosterLast) <= 0]
        AddScout->>DoubleKnotRoster: InsertRow(i, last, first, troop, program, period)
        Note over AddScout: inserted = true
      end
    end
    Note over AddScout: i++
  end
  AddScout->>DoubleKnotRoster: Dispose()

  AddScout->>Directory: Exists(rosterDir)
  Directory-->>AddScout: exists
  opt [exists]
    AddScout->>Directory: GetFiles(rosterDir\{program}, "{program lowercase}_{period}*")
    Directory-->>AddScout: files
  end

  alt [exists and files is not empty]
    Note over AddScout: paperworkPath = files[0]
    AddScout->>PPStatic: IsPaperworkSheet(paperworkPath)
    PPStatic-->>AddScout: isPaperwork
    alt [isPaperwork]
      AddScout->>AddScout: insert into paperwork template (see 6.5.4)
    else [otherwise]
      AddScout->>AddScout: insert into Excel spreadsheet (see 6.5.5)
    end
    Note over AddScout: Cursor = Default
    AddScout->>AddScout: OnClose() → Close()
  else [otherwise]
    AddScout->>MessageBox: Show("The paperwork for {program} does not exist")
    Note over AddScout: Cursor = Default
  end
  deactivate AddScout
```

The position where the scout is inserted into the paperwork depends on three
settings. SortScouts is read when the dialog is constructed; SortAlphabetically
and SortByTroop are read directly from the application settings at the time of
the insert. The comparisons below are against the existing row being examined,
with names in "Last, First" form and troops compared as integers. SortScouts
is on whenever either of the other two settings is on ([8.7](#87-configuration)).

| SortScouts | SortAlphabetically | SortByTroop | Insert before the first row where             |
|------------|--------------------|-------------|-----------------------------------------------|
| on         | on                 | on          | name <= row's name and troop <= row's troop   |
| on         | on                 | off         | name <= row's name                            |
| on         | off                | on          | troop <= row's troop                          |
| off        | off                | off         | name <= row's name                            |

#### 6.5.4 Insert into Paperwork Template

The diagram below shows how the scout is inserted into a filled paperwork
template. Each sheet is searched in turn. The scout is written into the first
empty row found, or inserted before the first row that satisfies the position
rule (see the table in [6.5.3](#653-add-scout-to-program)), whichever comes first.

```mermaid
sequenceDiagram
  autonumber
  participant AddScout as :AddScout
  activate AddScout
  Note over AddScout: paperworkPath is a paperwork template (from 6.5.3)

  create participant ProgramPaperwork as :ProgramPaperwork
  AddScout->>ProgramPaperwork: new(paperworkPath, false)
  Note over AddScout: k = 0, inserted = false

  loop [k < NumberOfSheets and not inserted]
    AddScout->>ProgramPaperwork: SelectSheet(k)
    Note over AddScout: l = ProgramPaperwork.StartRow
    loop [l < StartRow + SheetSize and not inserted]
      AddScout->>ProgramPaperwork: GetName(l)
      ProgramPaperwork-->>AddScout: rowName
      alt [rowName == null]
        AddScout->>ProgramPaperwork: SetName(l, "last, first")
        AddScout->>ProgramPaperwork: SetTroop(l, troop)
        Note over AddScout: inserted = true
      else [position rule holds for row l]
        Note over AddScout: GetName(l) and/or GetTroop(l) are read again,<br/>as the rule requires
        AddScout->>ProgramPaperwork: InsertRow(l, first, last, troop)
        Note over AddScout: inserted = true
      end
      Note over AddScout: l++
    end
    Note over AddScout: k++
  end

  AddScout->>ProgramPaperwork: Dispose()
  deactivate AddScout
```

#### 6.5.5 Insert into Excel Spreadsheet

The diagram below shows how the scout is inserted into a plain Excel
spreadsheet. The scout is inserted before the first row that satisfies the
position rule (see the table in [6.5.3](#653-add-scout-to-program)). If no row does, the scout is
appended after the last row.

```mermaid
sequenceDiagram
  autonumber
  participant AddScout as :AddScout
  activate AddScout
  Note over AddScout: paperworkPath is a plain spreadsheet (from 6.5.3)

  create participant ExcelSpreadsheet as :ExcelSpreadsheet
  AddScout->>ExcelSpreadsheet: new(paperworkPath, false)
  Note over AddScout: l = ExcelSpreadsheet.StartRow, inserted = false

  loop [l <= LastRow and not inserted]
    AddScout->>ExcelSpreadsheet: GetName(l) and/or GetTroop(l), as the rule requires
    ExcelSpreadsheet-->>AddScout: rowName, rowTroop
    opt [position rule holds for row l]
      AddScout->>ExcelSpreadsheet: InsertRow(l, first, last, troop)
      Note over AddScout: inserted = true
    end
    Note over AddScout: l++
  end

  opt [not inserted]
    alt [SortScouts]
      AddScout->>ExcelSpreadsheet: InsertRow(l, first, last, troop)
    else [otherwise]
      AddScout->>ExcelSpreadsheet: InsertRow(l + 1, first, last, troop)
    end
  end

  AddScout->>ExcelSpreadsheet: Dispose()
  deactivate AddScout
```

## 7 Deployment View

[↑ Contents](#contents)

Backsplice runs on a single Windows computer, the program director's computer
in their office ([9.5](#95-build-a-single-user-windows-desktop-application)). Apart from the Doubleknot export, the printer, and the
installer, everything Backsplice uses is on that computer.

### 7.1 Infrastructure

[↑ Contents](#contents)

```mermaid
flowchart LR
  subgraph GitHub["GitHub: Backsplice-Classic"]
    Release["Release<br/>Backsplice_1.1.exe<br/>(Inno Setup installer)"]
  end
  Doubleknot["Doubleknot<br/>(external registration system)"]
  subgraph PC["Program director's computer (Windows, .NET Framework 4.8)"]
    subgraph AppDir["Install folder (per user)"]
      App["Backsplice.exe"]
      SDK["DocumentFormat.OpenXml.dll"]
    end
    Excel["Microsoft Excel"]
    Export["Weekly export (.xlsx)"]
    Data[("Backsplice root<br/>templates and yearly data")]
    Settings[("user.config<br/>application settings")]
  end
  Printer["Printer"]

  Release -- "downloaded and run" --> AppDir
  Doubleknot -- "exported weekly" --> Export
  Export -- "selected in Create Paperwork<br/>and copied (6.1)" --> App
  App --> SDK
  SDK -- "reads and writes" --> Data
  App -- "COM Interop: print" --> Excel
  Excel --> Data
  Excel -- "prints paperwork" --> Printer
  App --> Settings
```

| Element | Description |
| --- | --- |
| Program director's computer | Windows computer in the program director's office, with the .NET Framework 4.8. The only computer Backsplice runs on. |
| Backsplice.exe | The Windows Forms application, targeting the .NET Framework 4.8, installed per user ([7.2](#72-installation)). |
| DocumentFormat.OpenXml.dll | The OpenXML SDK, version 2.16.0, installed alongside Backsplice.exe. Used to read and write `.xlsx` files ([8.2](#82-spreadsheet-access)). |
| Microsoft Excel | Must be installed on the same computer. Used through COM Interop to print ([8.2](#82-spreadsheet-access), [9.3](#93-use-the-openxml-sdk-for-spreadsheet-files)). The Interop types (Office 2013, version 15) are embedded in Backsplice.exe, so no Interop assembly is installed. |
| Backsplice root | `My Documents\Backsplice` by default, or a location chosen in Preferences ([8.1](#81-file-system-as-the-data-store)). Holds the default template directory and each year's rosters and paperwork. It is not backed up. |
| Application settings | .NET user settings, saved in a `user.config` file in the user's local application data folder ([8.7](#87-configuration)). |
| Weekly export | The Doubleknot export, saved on the computer by the program director and selected in Create Paperwork. Backsplice copies it into the week's folder ([9.4](#94-use-the-weekly-doubleknot-export-as-input)). |
| Printer | Any printer available to Excel on the computer, chosen in the print dialog each time paperwork is printed ([6.2](#62-print-paperwork)). |

### 7.2 Installation

[↑ Contents](#contents)

Backsplice is installed with an Inno Setup installer (`src/Setup/backsplice.iss`),
published as a release in the project's GitHub repository. The current version
is 1.1.

- The installer runs without administrator rights and installs for the
  current user only, in the Programs folder of the user's profile.
- It installs Backsplice.exe, Backsplice.exe.config, Backsplice.pdb, and
  DocumentFormat.OpenXml.dll.
- It installs `Default Blank.xlsx` in `My Documents\Backsplice\templates`,
  the default template directory when the default save location is used
  ([8.1](#81-file-system-as-the-data-store), [8.4](#84-paperwork-files)).
- It adds a Start menu shortcut and, optionally, a desktop shortcut, and
  offers to start Backsplice when it finishes.
- It does not install or check for the .NET Framework 4.8 or Excel.
- Program templates are not installed. The program director places them in
  the template directory ([8.4](#84-paperwork-files)).

### 7.3 Build and Release

[↑ Contents](#contents)

The solution, `src/Backsplice.sln`, contains the Backsplice application, a
backsplicelib library project, and Backsplice.Tests, an SDK-style xUnit v3
test project targeting .NET Framework 4.8. The application and backsplicelib
restore their NuGet packages (DocumentFormat.OpenXml and the Excel Interop
package) from `packages.config`; the test project uses package references.

Tests run in Visual Studio's Test Explorer. To run them from the command
line, build the solution with Visual Studio's MSBuild, then run
`dotnet test --project src\Backsplice.Tests --no-build`. The application
project cannot yet be built with the `dotnet` tools, because its forms
contain non-string resources. `global.json` at the repository root opts in
to the Microsoft Testing Platform mode of `dotnet test`, which xUnit v3
requires with the .NET 10 SDK. Tests that need Excel or a printer are marked
with a trait and excluded from the usual run (ADR 0001); there are none yet.

Releases are built by the GitHub Actions workflow "Create Draft Release" when
a tag is pushed. It restores and builds the solution with MSBuild in the
Release configuration, compiles the installer with Inno Setup, and creates a
draft GitHub release with the installer attached. The workflow's test step is
commented out, so tests are not run as part of a release.

### 7.4 Requirements on the Computer

[↑ Contents](#contents)

- Windows with the .NET Framework 4.8.
- Microsoft Excel, for Print Paperwork.
- A paperwork template for each program that should get its own paperwork,
  in the template directory, plus `Default Blank.xlsx` if NoTemplate is set to
  2 ([8.4](#84-paperwork-files), [9.7](#97-fall-back-when-a-program-has-no-template)).
- A printer.

## 8 Cross-cutting Concepts

[↑ Contents](#contents)

### 8.1 File System as the Data Store

[↑ Contents](#contents)

Backsplice has no database. All state lives in files under a single directory
tree, and each feature locates the files it needs by folder and file name.

**Directory resolution.** The Backsplice root directory is
`My Documents\Backsplice` by default, or `{configured directory}\Backsplice`
when the user chooses another location in Preferences. Paperwork is kept
per calendar year in `{root}\{year}`, referred to in this document as the save
directory. The year is the current calendar year when Backsplice starts. The
default template directory is `{root}\templates`, so it moves with the save
location. The error log path, `{save directory}\error_log.txt`, is defined but
nothing writes to it.

**Layout.**

```
{root}\
├── templates\                         default template directory (8.4)
│   ├── {Program}.xlsx                 one template per program
│   └── Default Blank.xlsx             fallback template
└── {year}\                            save directory
    └── Week {N}\
        ├── Week {N}.xls(x)            copy of the Doubleknot export
        └── {Program}\
            └── {program}_{period}.xlsx  paperwork or plain spreadsheet
```

**Naming conventions.**

| Item | Name | Written by | Found by |
| --- | --- | --- | --- |
| Week folder | `Week {N}` | Create Paperwork | Print, Find, Drop/Add (week lists use the last word of the folder name) |
| Roster copy | `Week {N}` + original extension | Create Paperwork | Find, Drop, Add (first file matching `Week {N}*`) |
| Program folder | program name as extracted from the roster | Create Paperwork | Print, Drop, Add |
| Paperwork file | lower-case program name, `_`, period, `.xlsx` | Create Paperwork | Print, Drop, Add (patterns on `{program}_{period}`); Print's period list uses the text between the first `_` in the path and the following `.` |

Print and the Print period list consider only files ending in `.xls` or
`.xlsx` whose path contains `_`.

**System of record.** Once paperwork has been created, the week's roster copy
and the paperwork files are the system of record. Find reads the roster copy;
Drop and Add change both the roster copy and the program's paperwork file
(see [6.4](#64-drop-program) and [6.5](#65-add-program)). The original Doubleknot export is not used again.

Files are opened, changed, and saved within a single operation. There is no
locking; Backsplice assumes a single user.

### 8.2 Spreadsheet Access

[↑ Contents](#contents)

Backsplice uses two technologies to work with spreadsheets.

- **OpenXML SDK.** The three wrapper classes, DoubleKnotRoster,
  ProgramPaperwork, and ExcelSpreadsheet, read and write `.xlsx` files
  directly, using the DocumentFormat.OpenXml package, currently version 2.16.0
  ([7.1](#71-infrastructure)). Excel is not required for these operations.
- **Excel COM Interop.** Used only to print paperwork
  (PrintPaperwork.PrintExcelFile). Creates an Excel application instance,
  turns off alerts, opens the workbook, acts on it, closes it without further
  changes, and releases the COM objects.

**Wrapper classes.**

| | DoubleKnotRoster | ProgramPaperwork | ExcelSpreadsheet |
| --- | --- | --- | --- |
| File | Week's roster copy | Copy of a program template | Created by the class if missing |
| Sheets | First only | All, selected by index | First only |
| Data rows | From row 2 (row 1 is a header) | Rows 13–31 on each sheet | From row 2 (row 1 is `Name`, `Troop`) |
| Columns | A last name, B first name, C troop, D description | A name, B troop | A name, B troop |
| String storage | Shared string table | Inline strings | Inline strings |
| Page header | Not used | Week, period, page x of y | Program and period, page x of y |
| Row count | `Rows`: number of rows, header included | 19 per sheet (`SheetSize`) | `LastRow`: number of rows, header included |

**Shared conventions.**

- A wrapper opens its file in the constructor, read-only or editable. If the
  file was opened for editing, `Dispose()` saves it.
- Callers address data by 1-based row number. Row *n* is the *n*th row
  element in the sheet, so a sheet is expected to have no missing rows.
- Within a row, cells are found by position, except DoubleKnotRoster's
  description cell, which is found by cell reference.
- Inserting or removing a row renumbers every row after it.

### 8.3 Doubleknot Roster Format

[↑ Contents](#contents)

The roster is a workbook exported from Doubleknot with a single sheet. Row 1
holds column headers, and each following row is one registration of one
person for one program offering or for the camp week. DoubleKnotRoster
interprets it as follows.

| Column | Header | Content | Interpretation |
| --- | --- | --- | --- |
| A | Last Name | Last name | Used as is (trimmed) |
| B | First Name | First name; missing in some camp-week rows | Used as is (trimmed) |
| C | Group Name (Registration) | Troop, council, and registration ID, such as `Troop 648, NCAC (3777474)`. Provisional campers are marked `Provisional Camper` | `PROVO` if the text contains "provisional" or "provo" (any case); otherwise the first run of digits, which is the troop number |
| D | Description | Program, period, start date and time, and offering ID, such as `Archery MB (period 1) Jun 24 2013 9:00AM (1189432)` | Program: text before the first `(`, with a trailing `MB` or `MBs` removed. Period: text inside the first parentheses. Period number: first whole number in the period, or −1 |

Any further columns in the export are ignored.

Programs include merit badges (`Archery MB`), BSA programs (`Brownsea`, `Snorkeling BSA`),
and other activities and events (`Night Climb`). Periods are
numbered time slots (`period 3`; capitalization varies), combined slots
(`Periods 1 & 2`, `all periods`), or named times (`Thursday Dinner`,
`Wed. Evening`).

Each person registered for the camp week has a row whose description reads
`{camp} Summer Camp Week {n} {date} ({ID})`. Every feature skips these rows.

All values are stored in the workbook's shared string table, and empty cells
are left out of the file. Because columns A–C are found by their position in
the row ([8.2](#82-spreadsheet-access)), a row with no first name cell is misread; this occurs only in
camp-week rows. Rows inserted by Add have only columns A–D, with the
description written as `{program} MB ({period})`.

### 8.4 Paperwork Files

[↑ Contents](#contents)

Each program offering has one paperwork file, which is either a filled
paperwork template or a plain spreadsheet.

**Templates.** Templates are kept in the template directory ([8.1](#81-file-system-as-the-data-store), [8.7](#87-configuration)), one
per program, named `{Program}.xlsx`, plus `Default Blank.xlsx`. Create
Paperwork copies the program's template, falling back according to the
MakePaperwork and NoTemplate settings ([8.7](#87-configuration), [6.1](#61-create-paperwork)). A template must provide:

- Names in column A and troops in column B, on rows 13–31, which holds 19
  scouts. Rows 1–31 must all exist, even where empty.
- A page header whose left section contains `Week`, followed later by `Period`.
  From `Week` onward, the left section is rewritten as `Week #_{N}_` and
  `Period #_{period}_`, with a leading "Period" word removed from the period.
  For the blank template, the program name is placed in front of the left
  section.
- A right header section, which is replaced on every sheet with
  "Page x of y".

When a program has more than 19 scouts, sheets are added. Each added sheet is a
copy of the first sheet with rows 13–31 cleared. Inserting a scout into a full
sheet moves its last scout to the top of the next sheet, adding a sheet if
needed. Removing a scout moves the first scout of the next sheet up, and a
sheet left empty is deleted.

**Plain spreadsheets.** Created from scratch by ExcelSpreadsheet: a single
sheet with a `Name`/`Troop` header row, scouts from row 2, a page header with
the program, period, and page number, and column widths fitted to the content.

**Telling them apart.** Drop and Add treat a file as a paperwork template if
its first sheet has a page footer, or it has a shared string table, or it has
more than one sheet (ProgramPaperwork.IsPaperworkSheet). Plain spreadsheets as
written by ExcelSpreadsheet have none of these.

### 8.5 Domain Concepts and Identity

[↑ Contents](#contents)

- **Scout.** Identified by first name, last name, and troop. There is no
  other identifier. Names appear in three forms: separate first and last name
  (roster), `Last, First` (paperwork files and Scout), and `First Last`
  (labels in the Find Scout and Drop/Add dialogs).
- **Troop.** A number held as text, or `PROVO` for provisional campers.
- **Program offering.** Identified by program name and period. A period is
  free text from the roster; text starting with "All", "Period", or "Late"
  is significant for ordering ([8.6](#86-ordering)).
- **Domain classes.**
  - *Scout* holds a scout's name as a single `Last, First` string and the
    troop as text, with a numeric form that is 0 when the text is not a
    number. Two Scout objects are equal when their name and troop text match
    exactly; Create Paperwork uses this to remove duplicate registrations
    within an offering.
  - *ScoutList* is a list of Scout objects for one offering, used during
    Create Paperwork. It sorts itself according to the sort settings ([8.6](#86-ordering)).
  - *CampProgram* holds one of a scout's registrations, as program name,
    period, and period number. Two CampProgram objects are equal when all
    three match; Find Scout uses this to remove duplicate registrations from
    its results, keeping the first of each.

### 8.6 Ordering

[↑ Contents](#contents)

| Where | What is ordered | Rule |
| --- | --- | --- |
| Create Paperwork ([6.1](#61-create-paperwork)) | Roster copy | Sorted by column D (description), ascending, before rows are grouped by program and period. |
| Create Paperwork ([6.1](#61-create-paperwork)) | Scouts in an offering | When SortScouts is on, ScoutList.Sort orders them by the sort settings (below) |
| Find Scout ([6.3.1](#631-search-roster-for-scout)) | A scout's registrations | "All" periods first, then numbered periods ascending, then everything else, in roster order within each group |
| Add ([6.5.3](#653-add-scout-to-program)) | Roster copy | Inserted before the first row of the same offering whose last name sorts at or after the scout's |
| Add ([6.5.3](#653-add-scout-to-program)–[6.5.5](#655-insert-into-excel-spreadsheet)) | Paperwork file | By name and/or troop, according to the sort settings (table in [6.5.3](#653-add-scout-to-program)) |

ScoutList.Sort reads SortAlphabetically and SortByTroop when it is called:

| SortAlphabetically | SortByTroop | Order |
| --- | --- | --- |
| on | on | Troop number, then name (`Last, First`) within each troop |
| on | off | Name (`Last, First`) |
| off | on | Troop number; order within a troop is unspecified |
| off | off | Not sorted: roster order |

Troop numbers are compared as integers, with non-numeric troops such as
`PROVO` counted as 0. Names are compared using the current culture.

### 8.7 Configuration

[↑ Contents](#contents)

Settings are .NET application settings, edited in the Preferences dialog and
saved when the user applies them.

| Setting | Meaning | Set in Preferences |
| --- | --- | --- |
| UseDefaultSaveDirectory, SaveDirectory | Where the Backsplice root is ([8.1](#81-file-system-as-the-data-store)) | Save location: default or other |
| UseDefaultTemplateDirectory, TemplateDirectory | Where templates are ([8.4](#84-paperwork-files)) | Template location: default or other |
| MakePaperwork | Fill templates (on) or create plain spreadsheets (off) | Create paperwork or spreadsheets |
| NoTemplate | When a program has no template: 1 skip, 2 blank template, 3 plain spreadsheet | No-template action; set to 3 when MakePaperwork is off |
| SortAlphabetically, SortByTroop | Sort keys for scouts | Two check boxes |
| SortScouts | Whether to sort scouts at all | Not set directly: on when either sort check box is on |

On a new installation, both directories are the defaults, MakePaperwork is
on, NoTemplate is 3, and both sort settings are on.

Other directories, a custom save or template location, are validated when
applied: the path must start with one of the computer's drives, and Backsplice
tries to create the directory.

Most code reads settings through static properties of BackspliceMain. AddScout
reads SortAlphabetically and SortByTroop directly from the settings. AddScout
reads SortScouts when the dialog is created. Other code reads settings at the
time of use.

### 8.8 User Interface Conventions

[↑ Contents](#contents)

- **Navigation.** The main form opens each feature as a modal dialog: Create
  Paperwork, Print Paperwork, Find Scout, Drop/Add, and Preferences. Print,
  Find, and Drop/Add are enabled only when the save directory contains at
  least one week folder, checked at startup and after Create Paperwork and
  Preferences close.
- **Week selection.** Each dialog lists the existing week folders and accepts
  only a listed week. Typed entries outside 1–8 are rejected.
- **Control state.** Each command is available from both a button and a menu
  item, enabled and disabled together by change handlers on the inputs.
  Invalid entries are highlighted in the InvalidEntry color.
- **Feedback.** A wait cursor during work, a progress bar in Create Paperwork,
  and message boxes for errors and completion.
- **Passing data between dialogs.** Dialogs pass a scout's details through
  constructor arguments, and read them back from their own labels. A dialog
  that opens another refreshes its display by searching again when the child
  closes: Find Scout after Drop/Add, and Drop/Add after Add Scout.

### 8.9 Long-Running Work

[↑ Contents](#contents)

Only Create Paperwork runs in the background. It uses a BackgroundWorker,
updates the progress bar through Control.Invoke, and restores the form when
the worker completes ([6.1](#61-create-paperwork)). Print, Find, Drop, and Add run on the UI thread.

### 8.10 Error Handling

[↑ Contents](#contents)

Errors are detected by checking for the expected folders and files, and
reported where they are detected with a message box, including from
BackspliceMain.FindScout, which then returns null. Exceptions are caught in
only two places: when Preferences creates a chosen directory, and when
ExcelSpreadsheet looks for column definitions while saving. All other
exceptions go to the default Windows Forms handler.

## 9 Architecture Decisions

[↑ Contents](#contents)

### 9.1 Use Existing Excel Paperwork Templates

[↑ Contents](#contents)

**Status:** Accepted

**Context.** Camp paperwork existed as Excel workbook templates before
Backsplice did. Staff printed the templates and filled them in by hand.
Printed paperwork is still required: many areas of camp have no electricity,
and staff need to fill in and refer to paperwork while moving around camp.
Completed paperwork is kept offline in binders.

**Decision.** Backsplice produces paperwork by filling copies of the existing
Excel templates with the scouts registered for each program offering, rather
than defining its own document format. Templates remain user-maintained Excel
workbooks, one per program ([8.4](#84-paperwork-files)).

**Rationale.** The templates were already in use and familiar to staff, and
the end product has to be a printed form that works without electricity.
Filling the existing templates automates the step that was done by hand
without changing the paperwork staff use in the field.

**Consequences.**

- Paper is the medium staff work from; the files exist to be printed. Print
  Paperwork ([6.2](#62-print-paperwork)) is a core function, not an export.
- What staff record on the paperwork exists only on paper, in the binders.
  Backsplice's files hold who is registered for each offering, not what
  happened during the week.
- Backsplice must follow the templates' layout rather than define it. The
  template contract in [8.4](#84-paperwork-files) (data rows 13–31, name and troop columns, the
  page header's Week and Period sections) describes what Backsplice expects
  of templates.
- Templates can be changed in Excel without changing Backsplice, as long as
  they keep to the contract in [8.4](#84-paperwork-files).
- A printed sheet holds a fixed number of scouts, so larger programs span
  several sheets with page numbering ([8.4](#84-paperwork-files)).
- The intended weekly sequence is Create Paperwork, then any drops and adds,
  then Print Paperwork, so that the printed paperwork includes all changes.
  Nothing in Backsplice enforces this order. A drop or add made after printing
  means the affected paperwork has to be printed again.

### 9.2 Store Data as Files, Without a Database

[↑ Contents](#contents)

**Status:** Accepted

**Context.** Backsplice's output is filled Excel templates that staff print
([9.1](#91-use-existing-excel-paperwork-templates)). Camp staff who use Backsplice are not technical users.

**Decision.** Backsplice keeps all of its data as files in a folder tree:
the week's roster copy and one paperwork file per program offering ([8.1](#81-file-system-as-the-data-store)).
There is no database.

**Rationale.** The paperwork has to exist as Excel files to be printed, so
the files are needed whatever else Backsplice stores. A database would make
searching for a scout and changing registrations (Drop/Add) easier, but it
would be much harder for non-technical users to work with than files they
can open in Excel and find in a folder.

**Alternatives considered.** A database, rejected because it is harder for
non-technical users to use, despite its advantages for searching and Drop/Add.

**Consequences.**

- Staff can find, open, print, and copy paperwork with Windows Explorer and
  Excel, without Backsplice.
- Each feature finds the data it needs by folder and file naming
  conventions ([8.1](#81-file-system-as-the-data-store)). Moving or renaming files outside Backsplice can make them
  invisible to it.
- Searching for a scout means reading the week's roster copy row by row
  ([6.3.1](#631-search-roster-for-scout)).
- Drop and Add must change two files, the roster copy and the program's
  paperwork, and keep them consistent themselves ([6.4](#64-drop-program), [6.5](#65-add-program)). There are no
  transactions or locking.

### 9.3 Use the OpenXML SDK for Spreadsheet Files

[↑ Contents](#contents)

**Status:** Accepted, November 2010; partly superseded by ADR 0002 (sorting)

**Context.** Backsplice originally used Excel COM Interop for all spreadsheet
work: reading the Doubleknot roster, reading and writing paperwork, sorting
the roster, and printing. Interop automates a running copy of Excel for every
operation. In 2010 the OpenXML SDK became an option. A test reading a
Doubleknot export with it was much faster than with COM Interop, and its API
was much nicer to work with.

**Decision.** Replace COM Interop with the OpenXML SDK 2.0 wherever possible.
The three wrapper classes (DoubleKnotRoster, ProgramPaperwork,
ExcelSpreadsheet) read and write `.xlsx` files directly with the SDK ([8.2](#82-spreadsheet-access)).
COM Interop is kept for printing (PrintPaperwork.PrintExcelFile) and for
sorting the roster copy (CreatePaperwork.SortRoster).

**Rationale.** The OpenXML SDK was much faster than COM Interop for reading
the roster, and its API was much nicer. COM Interop was kept where the SDK
offers no equivalent. The SDK does not support printing, and no other way to
print the workbooks was known. It also has no sort function; sorting the
roster with it would mean reading, reordering, and rewriting every row,
while Excel sorts the sheet in a single operation.

**Consequences.**

- Reading and writing roster and paperwork files no longer starts Excel, and
  is much faster.
- Excel is still required to create paperwork (sorting) and to print.
- Only `.xlsx` files can be read. Support for `.xls` rosters was intended to
  end with this change, but Create Paperwork still accepts `.xls` files, and
  DoubleKnotRoster then fails to open the copy. When an export arrives as
  `.xls`, the workaround is to open it in Excel and save it as `.xlsx` before
  creating paperwork.
- The wrappers work at the level of rows and cells in the file's XML, so
  callers address data by row number ([8.2](#82-spreadsheet-access)).
- The SDK has since been updated from version 2.0 to the DocumentFormat.OpenXml
  NuGet package, currently version 2.16.0 ([7.1](#71-infrastructure)).

### 9.4 Use the Weekly Doubleknot Export as Input

[↑ Contents](#contents)

**Status:** Accepted

**Context.** Camp registrations are managed in Doubleknot, an external
registration system. Each week, the program director exports that week's
registrations from Doubleknot as an Excel workbook. This was the established
process before Backsplice.

**Decision.** The weekly Doubleknot export is Backsplice's only input. Create
Paperwork copies the export into the week's folder ([8.1](#81-file-system-as-the-data-store)) and works from the
copy. From then on, the copy is the system of record for the week: Find reads
it, and Drop and Add change it ([6.3](#63-find-scout)–[6.5](#65-add-program)). Drops and adds are not entered in
Doubleknot.

**Rationale.** Backsplice fits the existing process: the program director
already produced a weekly Excel export from Doubleknot, so Backsplice takes
that export as it is.

**Consequences.**

- The roster format is defined by Doubleknot, not Backsplice ([8.3](#83-doubleknot-roster-format)). A change
  to the export's layout or description text requires a change to
  DoubleKnotRoster.
- Paperwork can only be created once the director has produced the week's
  export.
- After paperwork is created, the week's copy is the only up-to-date record
  of registrations. Doubleknot keeps the registrations as they were at export.
  The copy is not backed up ([7.1](#71-infrastructure)).
- Running Create Paperwork again for a week overwrites the copy with the
  export and regenerates the paperwork, discarding any drops and adds made
  since.

### 9.5 Build a Single-User Windows Desktop Application

[↑ Contents](#contents)

**Status:** Accepted

**Context.** Backsplice has one user, the program director, who works on a
Windows computer in their office. Backsplice is written for the .NET
Framework using Visual Studio.

**Decision.** Backsplice is a Windows Forms desktop application that runs on
the program director's computer, for a single user.

**Rationale.** With one user on one Windows computer, a desktop application
is all that is needed. Windows Forms was chosen because it was the .NET UI
technology the developer was familiar with, and Visual Studio made it
extremely easy to work with.

**Consequences.**

- There is no concurrent use to handle, so files are not locked ([8.1](#81-file-system-as-the-data-store)).
- Backsplice runs only on Windows with the .NET Framework 4.8, and needs
  Excel for printing ([7.4](#74-requirements-on-the-computer), [9.3](#93-use-the-openxml-sdk-for-spreadsheet-files)).
- The data is kept on the program director's computer, in My Documents by
  default, unless another save location is chosen ([8.7](#87-configuration)).
- The user interface is a main form with modal dialogs designed in Visual
  Studio ([8.8](#88-user-interface-conventions)). Each dialog contains the logic for its feature, alongside
  its event handlers.

### 9.6 Partition Stored Data by Year

[↑ Contents](#contents)

**Status:** Accepted

**Context.** Camp runs for 8 weeks each year, so the same week numbers, 1 to
8, recur every year.

**Decision.** Backsplice keeps each year's data in its own folder,
`{root}\{year}`, with the week folders inside it ([8.1](#81-file-system-as-the-data-store)). The year is the
current calendar year when Backsplice starts.

**Rationale.** To keep a running history of past years' rosters and
paperwork, instead of each year's week folders replacing the last year's.

**Consequences.**

- Past years remain on disk and can be opened in Windows Explorer and Excel.
  Nothing removes them, so the history grows each year.
- Backsplice itself works only with the current year. There is no way to
  select an earlier year in the application.
- Templates are not kept per year; every year uses the current templates
  ([8.4](#84-paperwork-files)).
- Week numbers are limited to 1–8, matching the length of the camp season
  ([8.8](#88-user-interface-conventions)).

### 9.7 Fall Back When a Program Has No Template

[↑ Contents](#contents)

**Status:** Accepted

**Context.** Camp program offerings change from year to year, so when
paperwork is created, a program in the roster may not have a template yet.
Some programs don't use a template at all and only need a list of the scouts
registered.

**Decision.** Backsplice has no list of programs. It takes the programs from
the roster ([8.3](#83-doubleknot-roster-format)) and looks for a template named after each one ([8.4](#84-paperwork-files)). When a
program has no template, the NoTemplate setting decides what happens: skip
the program, fill the blank template, or create a plain spreadsheet listing
the scouts. When MakePaperwork is off, every program gets a plain spreadsheet
([8.7](#87-configuration), [6.1](#61-create-paperwork)).

**Rationale.** Backsplice keeps working when program offerings change,
without needing to know which programs are and aren't offered. A program
that has no template, whether it hasn't been made yet or isn't needed, still
gets paperwork or a list without any change to Backsplice.

**Consequences.**

- A new program is handled as soon as it appears in the roster. Adding a
  template named after it gives it its own paperwork from then on.
- A template is used only if its file name matches the program name as
  extracted from the roster.
- The NoTemplate setting applies to every program without a template.
  Programs that don't use templates and programs whose template hasn't been
  made yet get the same treatment.
- When a program is skipped, it has no paperwork file. Find Scout still shows
  its registrations, but Drop and Add report that its paperwork does not
  exist, after changing the roster copy ([6.4](#64-drop-program), [6.5](#65-add-program)).
- Later features tell filled templates and plain spreadsheets apart by
  inspecting the file ([8.4](#84-paperwork-files)).

### 9.8 Later Decisions

[↑ Contents](#contents)

Decisions made after this document was first written are recorded as
separate ADRs:

| ADR | Decision | Status |
| --- | --- | --- |
| [0001](adr/0001-testing-approach.md) | Testing Approach | Accepted, implemented 2026-10-25 |
| [0002](adr/0002-roster-sorting.md) | Use the OpenXML SDK to Sort Doubleknot Rosters | Accepted, implemented 2026-11-07 |
| [0003](adr/0003-feature-logic-separation.md) | Separate Feature Logic from Forms | Proposed |

## 10 Quality Requirements

[↑ Contents](#contents)

### 10.1 Implicit Goals of the Current Design

[↑ Contents](#contents)

No quality requirements were defined when Backsplice was written. The goals
below were not documented, but they drove the architecture decisions in
section [9](#9-architecture-decisions) and describe what the current design is built to achieve.

| Implicit goal | What it means for Backsplice | Decisions |
| --- | --- | --- |
| Fit the existing process | Works from the weekly Doubleknot export and produces the paperwork camp already uses | [9.1](#91-use-existing-excel-paperwork-templates), [9.4](#94-use-the-weekly-doubleknot-export-as-input) |
| Usable by non-technical staff | Staff can find, open, and print files with Windows Explorer and Excel, without Backsplice | [9.2](#92-store-data-as-files-without-a-database) |
| Usable without electricity in the field | The end product is printed paperwork | [9.1](#91-use-existing-excel-paperwork-templates) |
| Unaffected by changes in program offerings | New or changed programs need no change to Backsplice | [9.7](#97-fall-back-when-a-program-has-no-template) |
| Fast enough for routine use | Reading and writing files does not wait on Excel | [9.3](#93-use-the-openxml-sdk-for-spreadsheet-files) |
| Keep a history | Past years' rosters and paperwork are kept | [9.6](#96-partition-stored-data-by-year) |

Qualities that were not goals, and that the design does not specifically
address, include data consistency between the roster copy and paperwork,
error handling and recovery, and support for more than one user.

### 10.2 Quality Scenarios for the Redesign

[↑ Contents](#contents)

The scenarios are listed in the priority order of the goals in section
[1.1](#11-quality-goals).

| Priority | Quality goal | Scenario |
| --- | --- | --- |
| 1 | Tested features | When the developer changes a feature such as Drop, they first write a failing test for the new behavior. The change is successful when that test passes and no other test fails. The tests run without Excel, a printer, or the user interface. |
| 2 | Replaceable external services | When the developer replaces the print service, they create a new implementation of the print service interface and swap it in, in a single place. |
| 3 | Replaceable user interface | When the developer replaces the Windows Forms user interface, they build a new one from scratch that plugs into the existing feature logic. The feature logic is unchanged and unaware that the user interface has changed. |

## 11 Risks and Technical Debt

[↑ Contents](#contents)

The items below are known problems in the current design and code. They were
found while writing this documentation and are listed by impact, without
proposed fixes.

Each item has an ID: R for a risk, TD for technical debt. IDs never change
and are never reused. When an item is resolved, it is removed and its ID is
retired, so references to an ID elsewhere, including in ADRs, stay correct.

### 11.1 Risks

[↑ Contents](#contents)

#### Loss or inconsistency of registration data

The week's roster copy is the only up-to-date record of registrations once
paperwork has been created ([9.4](#94-use-the-weekly-doubleknot-export-as-input)), so these have the highest impact.

- **R1. Re-creating paperwork discards drops and adds.** Running Create
   Paperwork again for a week overwrites the roster copy with the Doubleknot
   export and regenerates the paperwork ([9.4](#94-use-the-weekly-doubleknot-export-as-input)).
- **R3. Drop and Add can leave the roster copy and paperwork out of step.** Both
   change the roster copy before checking that the program's paperwork exists.
   If it doesn't, the user sees an error, but the roster copy has already
   changed ([6.4](#64-drop-program), [6.5.3](#653-add-scout-to-program)).
- **R4. Add can update the paperwork without updating the roster copy.** The
   scout is inserted into the roster copy only before an existing row whose
   last name sorts at or after the scout's. If the scout sorts last in the
   offering, nothing is inserted, and Find and Drop/Add do not see the new
   registration ([6.5.3](#653-add-scout-to-program)).
- **R5. Drop can miss the scout in paperwork templates.** The search covers rows
   13–30 of the first sheet only, so a scout on row 31 or on a later sheet is
   not removed from the paperwork ([6.4.2](#642-delete-from-program-paperwork)).
- **R6. Drop can skip a matching roster row.** After a row is removed, the rows
   below move up and the search moves on, so a matching row directly below a
   removed one is not checked ([6.4.1](#641-delete-from-doubleknot-roster)).
- **R7. Add's unsorted append to a plain spreadsheet leaves a gap.** The row is
   numbered one past the end, so its row number no longer matches its
   position, which later reads and writes depend on ([6.5.5](#655-insert-into-excel-spreadsheet), [8.2](#82-spreadsheet-access)).

- **R8. Registration data is not backed up.** The Backsplice root is kept only on
   the program director's computer ([7.1](#71-infrastructure)). If the computer or its disk fails,
   the week's roster copy, the only up-to-date record of registrations once
   paperwork has been created, is lost, along with the paperwork files and
   past years' history ([9.4](#94-use-the-weekly-doubleknot-export-as-input), [9.6](#96-partition-stored-data-by-year)).

#### Failures that stop an operation

- **R9. Find Scout fails when the week's roster copy is missing.** FindScout
   returns null after reporting the problem, and Find Scout then uses the
   result without checking ([6.3](#63-find-scout)).
- **R10. A troop number is read from the first number in the group name.** If a
    group name had no troop number, the registration ID would be read as the
    troop. If it had no number at all, the troop would be null, and Scout's
    hash code would fail while duplicates are removed ([8.3](#83-doubleknot-roster-format), [8.5](#85-domain-concepts-and-identity)). In the
    sample export, every group name starts with its troop number.
- **R11. Provisional campers break Add.** With a troop-based sort setting, Add
    converts troops to numbers and fails on `PROVO`. Inserted rows also store
    the troop as a number, which is invalid for `PROVO` ([6.5.3](#653-add-scout-to-program), [8.3](#83-doubleknot-roster-format)).
- **R12. `.xls` rosters are accepted but cannot be read.** The workaround is to
    save the export as `.xlsx` first ([9.3](#93-use-the-openxml-sdk-for-spreadsheet-files)).
- **R13. Create Paperwork can loop indefinitely.** If a program group begins in
    the last two rows of the sorted roster, the row counter is not advanced
    and the same group is processed repeatedly ([6.1](#61-create-paperwork)). This happens when the
    alphabetically last offering has one or two registrations; in the sample
    export it has nine.
- **R14. Create Paperwork can be started twice.** The Create menu item stays
    enabled while paperwork is being created, and starting a second run while
    the first is busy fails ([6.1](#61-create-paperwork)).
- **R15. A template without a page header element cannot be classified.**
    Checking whether a file is a paperwork template fails if its first sheet
    has no header/footer element ([8.4](#84-paperwork-files)).

#### Incorrect or incomplete results

- **R16. Printing all programs for one period prints nothing, or the wrong
    files.** The file pattern starts with the period, which paperwork file
    names never do, and the loop checks the wrong index ([6.2](#62-print-paperwork)).
- **R17. Add Scout's program list omits the last offering in the roster**, and
    its counts include duplicate registrations ([6.5.2](#652-load-available-programs)).
- **R18. Add's sorted inserts don't match Create Paperwork's ordering.** With
    both sort settings on, and with sorting off, Add places scouts differently
    from how Create Paperwork orders them ([8.6](#86-ordering)).
- **R19. Scouts with the same troop can be ordered differently on each run** when
    sorting by troop only ([8.6](#86-ordering)).
- **R20. Names containing spaces are split incorrectly** when Drop/Add reads the
    scout's name back from its label ([6.4](#64-drop-program), [6.5](#65-add-program)).
- **R21. A plain spreadsheet saved in Excel is treated as a paperwork template**
    afterwards, because the check depends on how ExcelSpreadsheet writes files
    ([8.4](#84-paperwork-files)).
- **R22. A custom save location nests each time Preferences is applied
    unchanged**, because the resolved path is shown and saved back. A path
    that cannot be created is reported, but the other settings are still
    applied and the dialog can be closed ([8.7](#87-configuration)).
- **R23. The progress bar can overrun** in Create Paperwork when a program is
    skipped ([6.1](#61-create-paperwork)).
- **R24. Ampersands may display incorrectly in page headers.** Program names and
    periods such as "Fish & Wildlife Management" and "Periods 1 & 2" are
    written into page headers, where `&` starts an Excel formatting code. The
    code that would escape it is commented out ([8.4](#84-paperwork-files)). Not confirmed by
    printing.
- **R25. Print's period list cuts periods at the first full stop**, so
    "Wed. Evening" is listed as "Wed" ([6.2](#62-print-paperwork)).
- **R26. The wrong records may be skipped** in Create Paperwork if the Doubleknot
    export changes in a way where `Summer Camp Week` no longer matches.

#### Operation

- **R27. A failed print may leave Excel running.** The COM objects are
    released only when printing succeeds, so a failure partway may
    leave the Excel process open ([TD5](#112-technical-debt)).
- **R28. There is no error log.** A path is defined, but nothing writes to it,
    and unexpected errors go to the default Windows Forms handler ([8.10](#810-error-handling)).

### 11.2 Technical Debt

[↑ Contents](#contents)

- **TD1. Few automated tests.** The Backsplice.Tests project (ADR 0001) has a
   single test, which checks that the roster builder's workbooks can be read
   by DoubleKnotRoster. No other behavior is covered yet, and the release
   workflow does not run the tests ([7.3](#73-build-and-release)). Backsplice
   is still mainly checked by using it. The problems in [11.1](#111-risks) were
   found by reading the code, not by tests, and some (such as
   R13 and R27) have not been confirmed by running
   it. The current structure also makes tests hard to add: feature logic
   lives in the forms (TD4), the wrapper classes ProgramPaperwork and
   ExcelSpreadsheet open real files in their constructors
   ([8.2](#82-spreadsheet-access)), printing needs Excel (TD5),
   and settings are read from static properties (TD7).
- **TD2. Roster format knowledge is spread across its callers.** Four features
   read the roster with their own row-number loops and their own
   "Summer Camp Week" filter. Grouping by offering is implemented twice, with
   different boundary conditions ([8.2](#82-spreadsheet-access), [8.3](#83-doubleknot-roster-format)).
- **TD3. The wrapper classes expose rows and cells, not registrations.** Callers
   work with row numbers, header offsets, sheet sizes, and sheet selection
   ([8.2](#82-spreadsheet-access)).
- **TD4. Feature logic lives in the forms.** Each dialog contains its feature's
   file handling and business rules, and the scout search is a static method
   on the main form that also shows message boxes ([8.8](#88-user-interface-conventions), [9.5](#95-build-a-single-user-windows-desktop-application)).
- **TD5. Remaining dependency on Excel.** The move to the OpenXML SDK ([9.3](#93-use-the-openxml-sdk-for-spreadsheet-files)) left
   one operation on Excel COM Interop: printing. Backsplice therefore still needs Excel installed
   and licensed on the program director's computer, automates a separate
   Excel process for this operation, and depends on Excel's COM interface
   behaving the same across versions. This operation cannot be tested
   without Excel (TD1).
- **TD6. Duplicated code.** The two OnFind methods, week validation in each
   dialog, six near-identical insert loops in Add, and the page header parsing
   in ProgramPaperwork.
- **TD7. Settings are read through different routes and at different times**
   ([8.7](#87-configuration)). ScoutList reads the main form's static settings to decide its own
   order ([8.6](#86-ordering)).
- **TD8. Unused code.** Two source files are no longer used: ScoutSorter.cs and
   Roster.cs. The backsplicelib project holds an unfinished extraction of
   ProgramPaperwork and a Spreadsheet class built on Roster; it depends on the
   Backsplice project and is not used by it or installed. The repository also
   holds a Mockups project that is not in the solution, a UML modeling
   project, and a help file project whose help file is not installed; the
   Help button in Preferences does nothing. Settings.cs is the empty settings stub Visual Studio generates
   and has no effect. Within the code that is used: the error log path, the
   period header string computed in fillRegularTemplate, the scout count
   marked `REMOVE` in Create Paperwork, the roster parameter of the three fill
   methods, the year computed in Print, the settings fields captured in
   CreatePaperwork, and the empty ProgressChanged handler.
- **TD9. Weak domain classes.** ScoutList is an untyped ArrayList, Scout's hash
   code uses the troop text where it means the name, and both Scout and
   CampProgram cast in Equals without checking the type. Scout holds the name
   as one string, while Drop and Add work with first and last names.
- **TD10. A data class depends on Windows Forms.** ExcelSpreadsheet measures text
    with TextRenderer to size its columns ([8.4](#84-paperwork-files)).
- **TD11. Naming.** The code uses `DoubleKnot` where the product is Doubleknot,
    and CampProgram represents a registration rather than a program.
- **TD12. Build and release.** The installer does not check
    for the .NET Framework 4.8 or Excel, so a missing prerequisite shows up
    only when Backsplice runs ([7.2](#72-installation)). In `app.config`, the default settings
    are declared under the name `Backsplicelib.Properties.Settings` rather
    than `Backsplice.Properties.Settings`; the defaults Backsplice uses come
    from the compiled settings class, which has the same values.
- **TD13. Installer ships PDB file** The installer ships an unnecessary file.

## 12 Glossary

[↑ Contents](#contents)

| Term | Meaning |
| --- | --- |
| Backsplice root | The folder that holds all Backsplice data and the default templates: `My Documents\Backsplice` or a chosen location ([8.1](#81-file-system-as-the-data-store)). |
| Blank template | `Default Blank.xlsx`, the template used for a program without its own template when NoTemplate is 2 ([9.7](#97-fall-back-when-a-program-has-no-template)). |
| Doubleknot | The external registration system camp uses. The code refers to it as `DoubleKnot`. |
| Doubleknot export | The Excel workbook of a week's registrations that the program director exports from Doubleknot. Backsplice's only input ([8.3](#83-doubleknot-roster-format), [9.4](#94-use-the-weekly-doubleknot-export-as-input)). |
| Drop / Add | Removing a scout from, or adding a scout to, a program offering after paperwork has been created ([6.4](#64-drop-program), [6.5](#65-add-program)). |
| MB | Merit Badge. Appears after a merit badge program's name in the roster's description column ([8.3](#83-doubleknot-roster-format)). |
| Paperwork | The file Backsplice produces for a program offering, printed and filled in by hand by staff ([8.4](#84-paperwork-files)). |
| Paperwork template | A user-maintained Excel workbook for one program, named after the program, which Backsplice fills with registered scouts ([8.4](#84-paperwork-files), [9.1](#91-use-existing-excel-paperwork-templates)). |
| Period | A time slot in the camp day in which a program offering meets: a numbered period, combined periods such as "Periods 1 & 2" or "all periods", or a named time such as "Thursday Dinner" ([8.3](#83-doubleknot-roster-format)). |
| Plain spreadsheet | An Excel Workbook file listing names and troops, created by Backsplice without a template ([8.4](#84-paperwork-files), [9.7](#97-fall-back-when-a-program-has-no-template)). |
| Program | An activity camp offers: a merit badge or another activity or event. Programs change from year to year ([9.7](#97-fall-back-when-a-program-has-no-template)). |
| Program director | The camp staff member who exports the roster and uses Backsplice. Its only user ([9.5](#95-build-a-single-user-windows-desktop-application)). |
| Program offering | A program at a particular period. The unit Backsplice creates paperwork for. |
| Provisional camper | A scout attending camp without their troop. The roster lists their troop with a "Provisional Camper" note; Backsplice records their troop as `PROVO` ([8.3](#83-doubleknot-roster-format)). |
| Registration | One scout signed up for one program offering. One row of the roster. |
| Roster copy | The copy of the Doubleknot export kept in the week's folder. After paperwork is created, the only up-to-date record of registrations ([9.4](#94-use-the-weekly-doubleknot-export-as-input)). |
| Save directory | The folder for the current year's data, `{root}\{year}` ([8.1](#81-file-system-as-the-data-store)). |
| Summer Camp Week registration | A roster row recording a person's registration for the camp week itself rather than a program. Skipped by every feature ([8.3](#83-doubleknot-roster-format)). |
| Troop | The scout's home unit, identified by number, or `PROVO` for provisional campers. |
| Week | One of the 8 weeks of the camp season, numbered 1 to 8 ([9.6](#96-partition-stored-data-by-year)). |