<!-- Keep a Changelog guide -> https://keepachangelog.com -->

# Crocodile for GitLab Changelog

## [2.12.1] - 21 December 2026
### Fixed
- Replacing an expired PAT token with a newly generated one
### Changed
- Enabled dynamic plugin updates without requiring an IDE restart

## [2.12] - 21 December 2026
### Added
- Added the ability to search variables by value
- Added a Happy New Year greeting dialog

## [2.11] - 01 November 2026
### Added
- Added French language support (localization).
- Added dedicated Undo / Redo actions to the plugin toolbar.
- Added ability to open the "Edit Variable" dialog via double-click.
- Added a settings configuration option to toggle the double-click dialog.

## [2.10.0] - 05 October 2026
### Added
- Added settings to toggle search suggestions on or off.
- Added settings to configure excluded search paths.
- Improved the right-click context menu for pipeline components.
- Minimized the Stage graphic layout to optimize screen space.

## [2.9.1] - 18 August 2026
### Added
- Pipeline notes now support clickable links.
- The Status Pane now includes useful shortcut links.
- Improved performance for pipeline notes.

## [2.9] - 26 July 2026
### Added
- Toolbar gear icon to open GitLab connection settings.

## [2.8.4] - 25 July 2026
### Added
- Loading label indicator for projects undergoing long indexing processes.
- Review prompt popup asking users to rate the plugin.

### Fixed
- Extraction logic for parsing the GitLab host domain and repository project path values across different remote URL formats.

## [2.8.3] - 23 July 2026
### Fixed
- Fixed an issue where GitLab host and project ID were undefined.
- Fixed a bug that broke the scroll-to-beginning behavior in the pipelines table.

## [2.8.2] - 14 July 2026
### Fixed
- Pipeline table update lag/freeze

## [2.8.1] - 12 July 2026
### Fixed
- Removed the white background from smart search fields.
- Fixed environment scope application for the "Copy/Move variables" action when multiple items are selected.

### Changed
- Replaced mouse-hover automatic selection in the pipeline table with a mouse click.
- Polished the user interface (UI).
- Restored the original content pane for the "Delete variable" dialog.

## [2.8] - 7 July 2026
### Added
- Added secure, encrypted pipeline notes. Content is visible only within the plugin to project participants

### Changed
- Polished the UI

### Fixed
- Fixed compatibility with GitLab remote URLs using HTTP

## [2.7.1] - 13 June 2026
### Added
 - Collapsible log pane for 'Jobs in a Pipeline' dialog

## [2.7] - 12 June 2026
### Added
 - An option to auto-start manual jobs inside the 'Jobs in a Pipeline' dialog
 - Great optimization for UI and background tasks
 - Support for new JetBrains IDE versions
 - Collapsible log pane for 'Jobs in a Pipeline' dialog

## [2.6] - 12 May 2026
### Added
- Full support for Undo/Redo of any user actions
- Create a tag/branch from a pipeline - context menu item
- Import only selected or all variables at once from a .env file
- Significant user interface improvements
- Optimized calls for pipeline mode

### Fixed
- Name validation for Rename tag/branch action

## [2.5] - 19 April 2026
### Added
- Support for platform versions up to 261.*
- Improved handling of the right-click action in the Create Tag/Branch dialog
- .gitlab-ci.yml files added to search paths for Find variable usage

## [2.4] - 27 January 2026
### Added
- Support for platform versions up to 253.*

### Fixed
- Tags and Branches order in Create Tag/Branch dialog
- Issue with unsuccessful download tags
- Folder node_modules excluded from search path for action Find variable usage
- Logs for pipeline jobs are read fast and completely
- Some language bundle entities
- Other minor bugs

## [2.3] - 23 October 2025
### Added
- Find a env variable usage among project files
- The value field in the "Create or Edit variable" dialog can now use search/replace means and shows the line number
- Clicking on a row in a "Pipeline commits" and "Create Tag or Branch" dialogs opens the Git Log
- Some dialog boxes are now resizable and no modal

### Fixed
- UI appearance for the main toolWindow panel
- Some UI issues, especially about scaling mode

## [2.2] - 22 September 2025
### Added
- Ability to create branches (all in one button Create tag/branch)
- Commit information tooltip for Create tag/branch dialog
- Ability to use the name of an existing tag/branch with automatic version incrementing 

### Fixed
- "Container Project@impl services was disposed" error when switching projects by closing one and opening another

## [2.1] - 10 September 2025
### Added
- Color correction for the font of Commit's dialog
- Anti-aliasing hint for the graphic of Stage component
- The size of the Stage panel has increased

## [2.0] - 05 September 2025
### Added
- PIPELINES!!! (That's why version 2 is here!)
- Mode switch button (V <--> P)
- More improvements and stability
### Fixed
- bugs of the previous 1 version

## [1.1.0] - 10 June 2025
### Added
- NEW FEATURE: Import variables from file!!!
### Fixed
- Refreshing variables by right click menu 'Reload'
- Selecting a Null environment after the environment creation->deletion procedure


## [1.0.12] - 3 June 2025
### Fixed
- Core algorithm for GitLab host & Project id definition
- Color of selected items in variable table
- Size for 'Create variable' & 'Add variable from collection' buttons
### Added
- Automatic hiding of sensitive data for the 'Collection of variables' window
### Changed
- Icon for 'Add variables to collection' button
- UI for variable's right click menu

## [1.0.11] - 29 May 2025
### Added
- Compatibility with upcoming IDEA 252.* release

## [1.0.10] - 26 May 2025
### Added
- Automatic hiding of sensitive data for variable values
### Fixed
- Appearance and text length of help balloon for variable search field
- Variable table flickering after update

## [1.0.9] - 14 May 2025
### Fixed
- Variable's table cell rendering
- EnvScope's chooser cell rendering
- Variable collection's table cell rendering
- Name of Delete environment action in main menu
### Changed
- Order of actions in main menu list
- Notification balloon showing time

## [1.0.8] - 12 May 2025
### Added
- Bracket autocomplete for search field
- Logic for excluding github.com server

## [1.0.7] - 11 May 2025
### Added
- IBM Plex Mono font for variable value field in Create / Edit variable dialog
### Fixed
- Create / Edit variable dialog's height insufficient due to arbitrary monospace font

## [1.0.6] - 09 May 2025
### Fixed
- Message for dialog

## [1.0.5] - 09 May 2025
### Added
- Extended search for variables
### Fixed
- Layout of environment scope menu items for the right-click popup window

## [1.0.4] - 08 May 2025
### Fixed
- Layout of environment scope menu items for the right-click popup window

## [1.0.3] - 08 May 2025
### Added
- Correct order of environments in chooser
### Fixed
- Recursive call to create variable when exception occurs

## [1.0.2] - 08 May 2025
### Added
- Link to help on configuring IDE password storage in some dialogs

## [1.0.1] - 08 May 2025
### Fixed
- Error updating variables after changing project
### Added
- Plugin stability with multiple open projects

## [1.0.0]
### Added
- Core service functions for the GitLab Rest API
- Variable managing logic
- Environments managing logic
- User interface elements (dialogs, ToolWindow, Balloons and so on)
- Plugin-specific UI elements (EnvScope's labels, variable description tooltips and so on)
- License
