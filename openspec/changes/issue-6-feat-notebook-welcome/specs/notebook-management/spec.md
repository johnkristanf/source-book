## ADDED Requirements

### Requirement: Notebooks sidebar
On welcome the sidebar SHALL be labeled "Notebooks" and contain a "New notebook" button, a "Search notebooks..." input, a "Recent" notebook list, and a footer summary of notebook and indexed-source counts. Each notebook entry SHALL show its name, source count, and recency (Source: issue #6).

#### Scenario: Notebook sidebar displays saved notebooks
- **WHEN** the welcome screen opens with saved notebooks
- **THEN** the sidebar shows each notebook's name, source count, and recency, plus the total notebook and indexed-source summary

#### Scenario: Empty notebook list
- **WHEN** no notebooks exist
- **THEN** the sidebar shows an empty list and a notebook count of 0 while keeping "New notebook" available

### Requirement: Filter notebooks in sidebar
Typing in the notebook search SHALL filter visible entries to those matching the query case-insensitively across displayed entry text, and clearing the search SHALL restore all entries (Source: issue #6).

#### Scenario: Search narrows notebook list
- **WHEN** the user types a query into "Search notebooks..."
- **THEN** only notebook entries whose displayed text contains the query are shown

#### Scenario: Search clearing restores list
- **WHEN** the user clears the notebook search input
- **THEN** all notebook entries are shown again

#### Scenario: No notebook matches
- **WHEN** the search query matches no notebook
- **THEN** the notebook list shows no entries

### Requirement: Select a notebook from the sidebar
Activating a notebook entry in the welcome sidebar SHALL open the notebook chat workspace for that notebook and set it as the active notebook context (Source: issue #6).

#### Scenario: Open a notebook
- **WHEN** the user activates a saved notebook entry in the welcome sidebar
- **THEN** the notebook chat workspace opens with that notebook as the active notebook

### Requirement: Create a notebook from the welcome sidebar
Activating "New notebook" on the welcome sidebar SHALL create an untitled notebook with zero sources, display it with "0 sources" and "Just now" recency, select or highlight it, and increment the notebook count (Source: issue #6).

#### Scenario: New notebook creation
- **WHEN** the user activates "New notebook" on the welcome sidebar
- **THEN** a new untitled notebook with 0 sources and "Just now" is added to the list and the notebook count increases by one

### Requirement: Notebook switcher display and filtering
On notebook chat the header SHALL show the active notebook title and total source badge, and a switcher control with `aria-expanded` state. Opening it SHALL show a searchable list of notebooks with names, source counts, and a selected check; typing SHALL filter options; clicking outside SHALL close it without changing selection (Source: issue #6).

#### Scenario: Open notebook switcher
- **WHEN** the user activates the header notebook switcher control
- **THEN** a list of notebooks with names, source counts, and a search input is shown and the control reports expanded state

#### Scenario: Filter notebook switcher options
- **WHEN** the user types into the switcher search input
- **THEN** only switcher options matching the query are shown

#### Scenario: Dismiss switcher without selecting
- **WHEN** the switcher is open and the user clicks outside it
- **THEN** the switcher closes and the previously active notebook remains selected

### Requirement: Notebook switcher selection and creation
Selecting a switcher notebook SHALL update the active notebook title, overview heading, and source badge before closing the switcher. Activating "New notebook" in the switcher SHALL add an untitled zero-source notebook, select it as active, and close the switcher (Source: issue #6).

#### Scenario: Select notebook from switcher
- **WHEN** the user selects another notebook in the header switcher
- **THEN** the active notebook title, overview heading, and source badge update and the switcher closes

#### Scenario: Create notebook from switcher
- **WHEN** the user activates "New notebook" inside the notebook switcher
- **THEN** a new untitled notebook with zero sources is added, selected as active, and the switcher closes
