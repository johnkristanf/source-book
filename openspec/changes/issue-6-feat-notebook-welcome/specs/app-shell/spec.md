## ADDED Requirements

### Requirement: Responsive workspace shell
The application SHALL render a workspace shell with a sticky header, a sidebar region, and a main content region. On desktop viewports the sidebar SHALL be visible beside main content; below the desktop breakpoint it SHALL start hidden and toggle visibility from a header sidebar button (Source: issue #6).

#### Scenario: Desktop layout shows the sidebar
- **WHEN** the workspace is displayed at or above the desktop breakpoint
- **THEN** the header is shown at the top and the sidebar is visible beside the main content

#### Scenario: Mobile sidebar toggle
- **WHEN** the workspace is displayed below the desktop breakpoint and the user activates the sidebar toggle
- **THEN** the sidebar becomes visible, and activating the toggle again hides it

### Requirement: Application header identity and context
The header SHALL show the "Source Book" brand with a book icon and the current workspace context. On welcome the context SHALL read "Workspace"; on notebook chat the header SHALL expose the notebook switcher, total source-count badge, and, on wider viewports, a Share control (Source: issue #6).

#### Scenario: Welcome header context
- **WHEN** the user is on the welcome screen
- **THEN** the header shows the "Source Book" brand and the "Workspace" context label

#### Scenario: Notebook chat header contexts
- **WHEN** the user is on a notebook chat screen
- **THEN** the header shows the active notebook title, source-count badge, theme control, and the Share control on wider viewports

### Requirement: Theme preference
The header SHALL provide a theme control with "Light", "Dark", and "System" options and the active option exposed via `aria-pressed`. Selecting an option SHALL apply that theme immediately, persist it in browser storage, and default to "Light" when none is stored; "System" SHALL follow `prefers-color-scheme` (Source: issue #6).

#### Scenario: Switch to dark theme
- **WHEN** the user selects "Dark" in the theme control
- **THEN** the workspace switches to the dark theme and "Dark" is marked pressed

#### Scenario: Theme preference persists
- **WHEN** the user has selected a theme and reloads the application
- **THEN** the stored theme preference is applied again

#### Scenario: System theme follows device preference
- **WHEN** the user selects "System" and the device prefers a dark color scheme
- **THEN** the workspace uses the dark theme

### Requirement: Accessible landmarks and focus
The shell SHALL expose semantic landmarks for header, sidebar/navigation, and main content, and SHALL keep header, sidebar, and composer controls keyboard operable with a visible focus indicator (Source: issue #6).

#### Scenario: Keyboard interaction
- **WHEN** the user navigates the workspace controls with the keyboard
- **THEN** focus moves to each interactive control in order and the focused control shows a visible focus indicator
