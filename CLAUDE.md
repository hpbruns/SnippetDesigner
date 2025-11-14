# CLAUDE.md - AI Assistant Guide for SnippetDesigner

This document provides comprehensive guidance for AI assistants working with the SnippetDesigner codebase.

## Project Overview

**SnippetDesigner** is a Visual Studio extension that enhances the IDE's code snippet functionality. It provides a rich snippet editor, search capabilities, and tools for managing code snippets across multiple languages.

**Current Target:** Visual Studio 2022 (main branch)
**Legacy Support:** VS 2015-2019 (pre-2022 branch)

### Supported Languages
C#, Visual Basic, C++, JavaScript, HTML, XML, SQL, XAML, TypeScript

### Core Features
1. **Snippet Editor** - Integrated editor for .snippet files with VS code highlighting
2. **Snippet Explorer** - Tool window for searching and managing snippets
3. **Export as Snippet** - Right-click menu to convert code selections to snippets
4. **Snippet Indexing** - Fast search across all snippets on the system

## Repository Structure

```
/home/user/SnippetDesigner/
├── src/                                    # All source code
│   ├── SnippetDesigner/                    # Main VS extension project
│   │   ├── CmdParser/                      # Command-line argument parsing
│   │   ├── CodeWindow/                     # Code editor component integration
│   │   ├── OptionPages/                    # VS Options/Settings pages
│   │   ├── Properties/                     # Assembly metadata
│   │   ├── Resources/                      # Icons, images, resource files
│   │   ├── SnippetEditor/                  # Main snippet editing UI
│   │   ├── SnippetExplorer/                # Snippet search/browse tool window
│   │   ├── SnippetIndex/                   # Snippet indexing for search
│   │   ├── Tagger/                         # Syntax highlighting for placeholders
│   │   ├── Templates/                      # Snippet file templates
│   │   ├── SnippetDesignerPackage.cs       # Main extension entry point (707 lines)
│   │   ├── EditorFactory.cs                # Creates SnippetEditor instances (213 lines)
│   │   ├── StringConstants.cs              # Centralized constants
│   │   ├── LanguageMaps.cs                 # Language name mappings
│   │   ├── source.extension.vsixmanifest   # VSIX package manifest
│   │   └── SnippetDesigner.vsct            # VS Command Table (menus, commands)
│   ├── SnippetLibrary/                     # Core snippet data model (separate from UI)
│   │   ├── Snippet.cs                      # Main snippet model (698 lines)
│   │   ├── SnippetFile.cs                  # File I/O operations (258 lines)
│   │   ├── Literal.cs                      # Snippet replacement parameters
│   │   └── ...                             # Other domain models
│   └── RegistryTools/                      # Windows registry utilities
│       └── RegistryLocations.cs            # VS installation path lookup
├── images/                                 # Documentation screenshots
├── readme.md                               # User-facing documentation
├── License.txt                             # Microsoft Public License
└── .gitignore                              # Git ignore rules
```

## Technology Stack

### Core Technologies
- **Language:** C# (.NET Framework 4.8)
- **Extension Type:** VSIX (Visual Studio Extension)
- **UI Frameworks:** Windows Forms, WPF
- **VS SDK:** Visual Studio SDK 17.x
- **Build System:** MSBuild (.csproj, .sln)

### Key Dependencies
- Microsoft.VisualStudio.SDK (17.0.32112.339)
- Microsoft.VisualStudio.Shell.Framework (17.0.32112.339)
- Microsoft.VSSDK.BuildTools (17.0.5234)
- envdte (17.0.32112.339) - VS automation

### Extensibility Mechanisms
- **MEF** (Managed Extensibility Framework) for component composition
- **IVsEditorFactory** for custom file type handling
- **AsyncPackage** for modern async VS integration
- **OleMenuCommand** for command integration

## Architecture

### Design Patterns

1. **Package Pattern**
   - Entry point: `SnippetDesignerPackage` inherits from `AsyncPackage`
   - Singleton instance pattern via `SnippetDesignerPackage.Instance`
   - Registers services, commands, tool windows, editor factories

2. **Factory Pattern**
   - `EditorFactory` implements `IVsEditorFactory`
   - Creates `SnippetEditor` instances for .snippet files

3. **Command Pattern**
   - Commands defined in SnippetDesigner.vsct
   - Handled via `OleMenuCommand` instances
   - Key commands: ShowSnippetExplorer, ExportToSnippet, CreateSnippet

4. **Separation of Concerns**
   - **SnippetLibrary**: Pure domain model (no UI dependencies)
   - **SnippetDesigner**: UI and VS integration layer
   - Clear boundary between data and presentation

5. **Repository Pattern**
   - `SnippetIndex` acts as repository for snippet search
   - XML-based persistence to AppData

6. **Observer Pattern**
   - `INotifyPropertyChanged` for property grid updates
   - Event-driven updates between components

### Threading Model

**CRITICAL:** VS extensions must respect Visual Studio's threading model.

```csharp
// Always check thread context before UI operations
ThreadHelper.ThrowIfNotOnUIThread();

// Use JoinableTaskFactory for async operations
await JoinableTaskFactory.SwitchToMainThreadAsync();
```

### Key Entry Points

1. **Package Initialization**
   - `SnippetDesignerPackage.InitializeAsync()` at src/SnippetDesigner/SnippetDesignerPackage.cs:466
   - Registers editor factory, commands, tool windows
   - Initializes snippet index

2. **Editor Creation**
   - `EditorFactory.CreateEditorInstance()` at src/SnippetDesigner/EditorFactory.cs
   - Opens .snippet files in custom editor

3. **Snippet Explorer**
   - `ShowSnippetExplorer` command opens tool window
   - `SnippetExplorerForm` provides search UI

4. **Export Functionality**
   - `ExportToSnippet` command in code editors
   - Creates snippet from selected text

## Key Files Deep Dive

### 1. SnippetDesignerPackage.cs (707 lines)
**Location:** src/SnippetDesigner/SnippetDesignerPackage.cs

**Purpose:** Main extension entry point and coordinator

**Key Methods:**
- `InitializeAsync()` - Sets up all extension components
- `CreateSnippet()` - Creates snippet from command line
- `ShowSnippetExplorer()` - Opens Snippet Explorer window
- `ExportToSnippet()` - Converts selection to snippet

**Important Fields:**
- `Instance` - Singleton package instance
- `snippetIndex` - Global snippet search index

### 2. Snippet.cs (698 lines)
**Location:** src/SnippetLibrary/Snippet.cs

**Purpose:** Core snippet data model

**Key Properties:**
```csharp
- Title, Author, Description
- Code (snippet content)
- Language (C#, VB, etc.)
- Literals (replacement parameters)
- References (assembly references)
- Imports (namespace imports)
```

**XML Format:** Conforms to Visual Studio CodeSnippet schema
**Namespace:** `http://schemas.microsoft.com/VisualStudio/2005/CodeSnippet`

### 3. SnippetFile.cs (258 lines)
**Location:** src/SnippetLibrary/SnippetFile.cs

**Purpose:** File I/O for snippet files

**Key Methods:**
- `LoadFromFile()` - Deserializes .snippet XML
- `SaveToFile()` - Serializes to .snippet format
- XML validation against schema

### 4. SnippetIndex.cs (518 lines)
**Location:** src/SnippetDesigner/SnippetIndex/SnippetIndex.cs

**Purpose:** Searchable index of all snippets

**Search Algorithm:**
- Weighted field ranking system
- Title: 10, Code: 5, Description: 3, Keywords: 2, Filename: 2
- Regex matching with word boundaries
- LINQ-based query execution

**Persistence:** XML serialization to user AppData

### 5. LanguageMaps.cs
**Location:** src/SnippetDesigner/LanguageMaps.cs

**Purpose:** Maps between display names, schema names, export names

**Important Constants:**
```csharp
- LanguageDisplayNames: User-visible names
- LanguageSchemaNames: XML schema identifiers
- LanguageExportNames: VS editor identifiers
```

### 6. source.extension.vsixmanifest
**Location:** src/SnippetDesigner/source.extension.vsixmanifest

**Purpose:** VSIX package metadata

**Defines:**
- Extension name, version, description
- VS version compatibility
- Assets (MEF components, VS packages)
- Prerequisites and dependencies

## Coding Conventions

### Naming Conventions
- **Namespaces:** `Microsoft.SnippetDesigner`, `Microsoft.SnippetLibrary`
- **Classes:** PascalCase
- **Methods:** PascalCase
- **Private fields:** camelCase (no underscore prefix)
- **Constants:** PascalCase with `const` keyword
- **Properties:** PascalCase

### Code Organization
```csharp
// Typical class structure
namespace Microsoft.SnippetDesigner
{
    using System;
    using Microsoft.VisualStudio.Shell;

    public class ExampleClass : IDisposable
    {
        // Constants
        private const int DefaultValue = 100;

        // Fields
        private readonly object syncLock;
        private string currentValue;

        // Properties
        public string CurrentValue
        {
            get => currentValue;
            set => currentValue = value;
        }

        // Constructor
        public ExampleClass()
        {
            syncLock = new object();
        }

        // Public methods
        public void DoSomething()
        {
            ThreadHelper.ThrowIfNotOnUIThread();
            // Implementation
        }

        // Dispose pattern
        public void Dispose()
        {
            Dispose(true);
            GC.SuppressFinalize(this);
        }

        protected virtual void Dispose(bool disposing)
        {
            if (disposing)
            {
                // Cleanup
            }
        }
    }
}
```

### XML Manipulation

**Important:** Snippet files use specific XML namespace and structure.

```csharp
// Always use namespace manager for XPath
XmlNamespaceManager nsManager = new XmlNamespaceManager(doc.NameTable);
nsManager.AddNamespace("ns1", "http://schemas.microsoft.com/VisualStudio/2005/CodeSnippet");

XmlNode node = doc.SelectSingleNode("//ns1:CodeSnippet", nsManager);
```

### Error Handling

```csharp
// Typical error handling pattern
try
{
    // Operation
}
catch (Exception ex)
{
    // Log to VS output window
    ActivityLog.LogError(this.GetType().FullName, ex.Message);

    // Show message to user if appropriate
    VsShellUtilities.ShowMessageBox(
        this,
        ex.Message,
        "Error",
        OLEMSGICON.OLEMSGICON_CRITICAL,
        OLEMSGBUTTON.OLEMSGBUTTON_OK,
        OLEMSGDEFBUTTON.OLEMSGDEFBUTTON_FIRST);
}
```

## Development Workflows

### Building the Extension

```bash
# Build solution
msbuild src/SnippetDesigner.sln /p:Configuration=Release

# Output: VSIX file in bin/Release folder
```

**Build Requirements:**
- Visual Studio 2022
- .NET Framework 4.8 SDK
- Visual Studio SDK

### Testing Changes

**Note:** No automated test framework exists in this codebase.

**Manual Testing:**
1. Build solution in Debug mode
2. Press F5 to launch Experimental Instance of VS
3. Test changes in isolated VS environment
4. Check VS Activity Log for errors: `%AppData%\Microsoft\VisualStudio\17.0\ActivityLog.xml`

### Debugging

**Launch Configuration:**
- Set SnippetDesigner as startup project
- Debug target: Experimental Instance of Visual Studio
- Attach debugger to devenv.exe process

**Key Debugging Points:**
- Package initialization: `SnippetDesignerPackage.InitializeAsync()`
- Command execution: Command handler methods
- Editor creation: `EditorFactory.CreateEditorInstance()`
- Search: `SnippetIndex.PerformSnippetSearch()`

### Adding New Language Support

1. **Update LanguageMaps.cs**
   - Add to `LanguageDisplayNames` dictionary
   - Add to `LanguageSchemaNames` dictionary
   - Add to `LanguageExportNames` dictionary

2. **Update StringConstants.cs**
   - Add language constant if needed

3. **Update source.extension.vsixmanifest**
   - Add file extension association if needed

4. **Test snippet creation and editing** for new language

## Common Tasks

### Task: Add a New Command

1. **Define in .vsct file** (src/SnippetDesigner/SnippetDesigner.vsct)
   ```xml
   <Button guid="guidSnippetDesignerCmdSet" id="cmdidNewCommand" priority="0x0100">
     <CommandFlag>DefaultInvisible</CommandFlag>
     <CommandFlag>DynamicVisibility</CommandFlag>
     <Strings>
       <ButtonText>New Command</ButtonText>
     </Strings>
   </Button>
   ```

2. **Add GUID/ID constants** to GuidList and PkgCmdIDList classes

3. **Register in SnippetDesignerPackage.InitializeAsync()**
   ```csharp
   var commandService = await GetServiceAsync(typeof(IMenuCommandService)) as OleMenuCommandService;
   var menuCommandID = new CommandID(GuidList.guidSnippetDesignerCmdSet, (int)PkgCmdIDList.cmdidNewCommand);
   var menuItem = new OleMenuCommand(NewCommandCallback, menuCommandID);
   commandService.AddCommand(menuItem);
   ```

4. **Implement handler method**
   ```csharp
   private void NewCommandCallback(object sender, EventArgs e)
   {
       ThreadHelper.ThrowIfNotOnUIThread();
       // Implementation
   }
   ```

### Task: Modify Snippet Property

1. **Update Snippet.cs** (src/SnippetLibrary/Snippet.cs)
   - Add property with `INotifyPropertyChanged` support
   - Update XML serialization/deserialization logic
   - Handle XPath queries with namespace

2. **Update SnippetEditor UI** if property should be editable
   - Add control to SnippetEditorForm
   - Bind to snippet property

3. **Update search indexing** if property should be searchable
   - Modify SnippetIndex.cs to include in search

### Task: Modify Search Algorithm

**Location:** src/SnippetDesigner/SnippetIndex/SnippetIndex.cs:518

**Current Ranking Weights:**
```csharp
Title: 10
Code: 5
Description: 3
Keywords: 2
Filename: 2
```

**To Modify:**
1. Update `PerformSnippetSearch()` method
2. Adjust weight multipliers in LINQ query
3. Test search results with various queries

### Task: Add New UI Element to Snippet Editor

1. **Update SnippetEditorForm** (Windows Forms designer)
   - Add controls via designer or code
   - Set up event handlers

2. **Bind to Snippet model**
   - Use data binding or manual property sync
   - Ensure `INotifyPropertyChanged` events fire

3. **Update layout** for proper resizing behavior

## Important Patterns to Follow

### 1. Always Check UI Thread Context

```csharp
public void SomeMethod()
{
    ThreadHelper.ThrowIfNotOnUIThread();
    // Safe to access UI elements
}
```

### 2. Use JoinableTaskFactory for Async Operations

```csharp
await JoinableTaskFactory.SwitchToMainThreadAsync();
// Now on UI thread
```

### 3. Proper Service Acquisition

```csharp
// In async context (preferred)
var service = await GetServiceAsync(typeof(SServiceType)) as IServiceInterface;

// In sync context (avoid if possible)
var service = GetService(typeof(SServiceType)) as IServiceInterface;
```

### 4. XML Namespace Handling

```csharp
// ALWAYS use namespace manager for snippet XML
XmlNamespaceManager nsManager = new XmlNamespaceManager(doc.NameTable);
nsManager.AddNamespace("ns1", "http://schemas.microsoft.com/VisualStudio/2005/CodeSnippet");
```

### 5. Dispose Pattern

```csharp
public class MyComponent : IDisposable
{
    private bool disposed = false;

    public void Dispose()
    {
        Dispose(true);
        GC.SuppressFinalize(this);
    }

    protected virtual void Dispose(bool disposing)
    {
        if (!disposed)
        {
            if (disposing)
            {
                // Dispose managed resources
            }
            disposed = true;
        }
    }
}
```

### 6. ActivityLog for Diagnostics

```csharp
using Microsoft.VisualStudio.Shell;

ActivityLog.LogInformation("SnippetDesigner", "Information message");
ActivityLog.LogWarning("SnippetDesigner", "Warning message");
ActivityLog.LogError("SnippetDesigner", "Error message");
```

## Things to Avoid

### DON'T: Block UI Thread

```csharp
// BAD - blocks UI thread
var result = SomeLongRunningOperation();

// GOOD - use async
var result = await SomeLongRunningOperationAsync();
```

### DON'T: Access UI from Background Thread

```csharp
// BAD - crashes if not on UI thread
textBox.Text = "value";

// GOOD - switch to UI thread first
await JoinableTaskFactory.SwitchToMainThreadAsync();
textBox.Text = "value";
```

### DON'T: Forget XML Namespace in XPath

```csharp
// BAD - returns null because namespace not specified
var node = doc.SelectSingleNode("//CodeSnippet");

// GOOD - uses namespace manager
var node = doc.SelectSingleNode("//ns1:CodeSnippet", nsManager);
```

### DON'T: Hard-code VS Installation Paths

```csharp
// BAD - path varies by VS version and installation
var path = @"C:\Program Files\Microsoft Visual Studio\2022\...";

// GOOD - use RegistryLocations utility
var path = RegistryLocations.GetVisualStudioInstallPath();
```

### DON'T: Modify SnippetLibrary to Depend on UI

The SnippetLibrary project is a pure domain model and must remain UI-agnostic. It should have NO references to:
- System.Windows.Forms
- System.Windows (WPF)
- Microsoft.VisualStudio.* (except minimal shared contracts)

## File Reference Quick Guide

| Purpose | File Location | Lines |
|---------|--------------|-------|
| Main entry point | src/SnippetDesigner/SnippetDesignerPackage.cs | 707 |
| Editor factory | src/SnippetDesigner/EditorFactory.cs | 213 |
| Snippet model | src/SnippetLibrary/Snippet.cs | 698 |
| File I/O | src/SnippetLibrary/SnippetFile.cs | 258 |
| Search index | src/SnippetDesigner/SnippetIndex/SnippetIndex.cs | 518 |
| Language mappings | src/SnippetDesigner/LanguageMaps.cs | - |
| Constants | src/SnippetDesigner/StringConstants.cs | - |
| Commands | src/SnippetDesigner/SnippetDesigner.vsct | - |
| VSIX manifest | src/SnippetDesigner/source.extension.vsixmanifest | - |
| Editor UI | src/SnippetDesigner/SnippetEditor/SnippetEditor.cs | - |
| Explorer UI | src/SnippetDesigner/SnippetExplorer/SnippetExplorerForm.cs | - |

## Visual Studio Snippet XML Schema

Snippet files (.snippet) follow this structure:

```xml
<?xml version="1.0" encoding="utf-8"?>
<CodeSnippets xmlns="http://schemas.microsoft.com/VisualStudio/2005/CodeSnippet">
  <CodeSnippet Format="1.0.0">
    <Header>
      <Title>Snippet Title</Title>
      <Author>Author Name</Author>
      <Description>Description</Description>
      <Shortcut>shortcut</Shortcut>
      <SnippetTypes>
        <SnippetType>Expansion</SnippetType>
      </SnippetTypes>
    </Header>
    <Snippet>
      <Declarations>
        <Literal>
          <ID>variable</ID>
          <Default>defaultValue</Default>
          <ToolTip>Description</ToolTip>
        </Literal>
      </Declarations>
      <Code Language="CSharp">
        <![CDATA[Console.WriteLine($variable$);]]>
      </Code>
    </Snippet>
  </CodeSnippet>
</CodeSnippets>
```

## Registry Locations

SnippetDesigner reads VS configuration from Windows Registry:

**VS Installation:**
- `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\VisualStudio\{version}`

**Snippet Directories:**
- `HKEY_CURRENT_USER\Software\Microsoft\VisualStudio\{version}\Languages\CodeExpansions\{language}\Paths`

**Handled by:** src/RegistryTools/RegistryLocations.cs

## MEF Components

MEF (Managed Extensibility Framework) components in the Tagger directory:

1. **SnippetReplacementTagger** - Highlights $variable$ tokens
2. **SnippetReplacementTaggerProvider** - Creates tagger instances
3. **ClassificationType** - Defines classification names
4. **ClassificationFormat** - Defines visual styles

Export attributes make components discoverable:
```csharp
[Export(typeof(ITaggerProvider))]
[ContentType("code")]
```

## Troubleshooting

### Extension Not Loading

1. Check ActivityLog.xml in `%AppData%\Microsoft\VisualStudio\17.0\`
2. Verify VSIX manifest is valid
3. Ensure all dependencies are installed
4. Check that package is registered correctly

### Snippet Editor Not Opening

1. Verify EditorFactory registration in Package.Initialize
2. Check .snippet file association
3. Confirm EditorFactory.CreateEditorInstance executes

### Search Not Finding Snippets

1. Check index file location (SnippetDesignerOptions)
2. Verify index is being updated
3. Confirm snippet directories in registry
4. Test regex patterns in search algorithm

### UI Thread Errors

Add `ThreadHelper.ThrowIfNotOnUIThread()` at method entry or use:
```csharp
await JoinableTaskFactory.SwitchToMainThreadAsync();
```

## Additional Resources

- [Building the Code Wiki](https://github.com/mmanela/SnippetDesginer/wiki/Building-the-code)
- [Creating Snippets Wiki](https://github.com/mmanela/SnippetDesginer/wiki/Creating-a-snippet-from-scratch)
- [Managing Snippets Wiki](https://github.com/mmanela/SnippetDesginer/wiki/Manage-Existing-Snippets)
- [VS Marketplace - Snippet Designer 2022](https://marketplace.visualstudio.com/items?itemName=vs-publisher-2795.SnippetDesigner2022)

## Version Information

**Current Branch:** main (VS 2022 only)
**Legacy Branch:** pre-2022 (VS 2015-2019)
**Target Framework:** .NET Framework 4.8
**VS SDK Version:** 17.x

---

*This document was generated to assist AI assistants in understanding and working with the SnippetDesigner codebase effectively.*
