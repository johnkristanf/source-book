## ADDED Requirements

### Requirement: Welcome screen entry content
The welcome screen SHALL show a centered sparkle icon, heading "Start a new research notebook", explanatory copy, two quick-action cards ("Upload documents" and "Add web URL or notes"), a composer, and three starter prompt chips ("Summarize a research paper", "Compare two PDFs", "Extract key citations") (Source: issue #6).

#### Scenario: Welcome screen renders onboarding content
- **WHEN** the user opens the welcome screen
- **THEN** the welcome heading, explanatory copy, both quick-action cards, composer, model selector, "Start chat" control, and three starter prompt chips are visible

#### Scenario: Welcome quick actions open upload dialog
- **WHEN** the user activates the "Upload documents" or "Add web URL or notes" quick-action card
- **THEN** the upload source dialog opens

### Requirement: Welcome composer composition
The welcome composer SHALL show placeholder "Upload a source or ask a question to start a fresh notebook...", an "Upload source" action, a model selector, and a "Start chat" submit control (Source: issue #6).

#### Scenario: Welcome composer displays controls
- **WHEN** the welcome screen is shown
- **THEN** the composer displays the placeholder, "Upload source", model selector, and "Start chat" controls

### Requirement: Starter and suggested prompts fill the composer
Activating a starter prompt chip on welcome or a suggested prompt chip in the notebook overview card SHALL set the composer text to the prompt label and focus the composer textarea (Source: issue #6).

#### Scenario: Starter prompt inserts prompt text
- **WHEN** the user activates the "Compare two PDFs" starter prompt chip
- **THEN** the welcome composer textarea contains "Compare two PDFs" and receives focus

#### Scenario: Suggested prompt inserts prompt text
- **WHEN** the user activates the "Summarize key claims" suggested prompt chip
- **THEN** the notebook chat composer textarea contains "Summarize key claims" and receives focus

### Requirement: AI model selector display
The welcome composer SHALL include a model selector defaulting to "Gemini 2.5 Pro". Opening it SHALL show a listbox with "Gemini 2.5 Pro", "Gemini 2.5 Flash", "Claude 3.7 Sonnet", and "GPT-4o" with short descriptions; the selected option SHALL be marked `aria-selected="true"` with a check indicator (Source: issue #6).

#### Scenario: Open model selector
- **WHEN** the user opens the model selector
- **THEN** the listbox shows the four model options and marks the active model as selected

### Requirement: AI model selector selection and dismissal
Selecting a model option SHALL update the visible active model label and close the listbox. Clicking outside an open listbox SHALL close it without changing the active model (Source: issue #6).

#### Scenario: Select a different model
- **WHEN** the user opens the model selector and selects "Claude 3.7 Sonnet"
- **THEN** the selector label updates to "Claude 3.7 Sonnet" and the menu closes

#### Scenario: Dismiss model selector without selecting
- **WHEN** the model selector menu is open and the user clicks outside it
- **THEN** the menu closes and the active model label is unchanged

### Requirement: Upload source dialog triggers and dismissal
The application SHALL provide an upload source dialog with `role="dialog"`, `aria-modal="true"`, and title "Upload source". It SHALL open from welcome quick cards and upload actions, and from notebook chat sidebar, composer, and compact upload actions; close and "Cancel" SHALL dismiss it without adding a source (Source: issue #6).

#### Scenario: Open and cancel upload dialog
- **WHEN** the user opens the upload source dialog and activates "Cancel" or the close button
- **THEN** the dialog closes and no source is added

#### Scenario: Open chat upload dialog from sidebar
- **WHEN** the user activates the notebook chat sidebar "Upload source" button
- **THEN** the upload source dialog opens

### Requirement: Upload source dialog content
The upload dialog SHALL show a file drop/choose area with "Choose a file or drag it here", "PDF, DOCX, TXT, or Markdown up to 25 MB", and a file input accepting `.pdf`, `.txt`, `.md`, and `.docx` (Source: issue #6).

#### Scenario: Upload dialog states accepted formats
- **WHEN** the upload source dialog is open
- **THEN** it displays the accepted file types, the 25 MB limit copy, and a file chooser accepting `.pdf`, `.txt`, `.md`, and `.docx`

### Requirement: Upload source dialog source actions
Choosing a local file or "Add sample paper" in notebook chat SHALL append a selected source entry with name and metadata to the sources list and close the dialog. On welcome, "Open notebook" SHALL open the notebook workspace (Source: issue #6).

#### Scenario: Choose a file in notebook chat
- **WHEN** the user chooses a local file in the upload dialog from notebook chat
- **THEN** a selected source entry with the file name and type/size metadata is appended and the dialog closes

#### Scenario: Add sample source in notebook chat
- **WHEN** the user activates "Add sample paper" in the upload dialog from notebook chat
- **THEN** a new selected sample source entry is appended and the dialog closes

#### Scenario: Continue from welcome upload dialog
- **WHEN** the user activates "Open notebook" in the upload dialog from welcome
- **THEN** the notebook workspace opens

### Requirement: Sources sidebar display
The notebook chat sidebar SHALL be labeled "Sources" and show an "Upload source" button, "Search sources..." input, "Select all sources" checkbox with selected/total count, and source entries with checkbox, type icon, file name, and metadata (Source: issue #6).

#### Scenario: Sources sidebar displays sources
- **WHEN** notebook chat opens with uploaded sources
- **THEN** each source entry shows a checkbox, type icon, name, and metadata alongside the search and select-all controls

### Requirement: Source selection and grounding indicators
Changing source checkboxes SHALL update selected/total count, grounding status ("<n> sources active for AI grounding"), composer count ("<n> sources active"), and composer placeholder ("Ask about your <n> selected sources..." or "Select or upload a source to start..." when none selected). "Select all sources" SHALL select or deselect all sources and reflect all-selected state (Source: issue #6).

#### Scenario: Uncheck one source
- **WHEN** the user unchecks one source
- **THEN** the selected/total count, grounding status, composer count, and composer placeholder update to the new selected count

#### Scenario: No sources selected
- **WHEN** the user deselects every source
- **THEN** the grounding status shows 0 active sources, the composer count shows "0 sources active", and the placeholder reads "Select or upload a source to start..."

#### Scenario: Select all toggles sources
- **WHEN** the user toggles "Select all sources" off and back on
- **THEN** all source checkboxes are deselected and then all are selected, with counts updated accordingly

### Requirement: Filter sources
Typing in "Search sources..." SHALL filter source entries case-insensitively by displayed text, and clearing the input SHALL restore all entries (Source: issue #6).

#### Scenario: Filter sources
- **WHEN** the user types in "Search sources..."
- **THEN** only source entries whose displayed text matches the query remain visible, and clearing the input restores all entries

### Requirement: Notebook overview card
The notebook chat main area SHALL show an overview card with the active notebook title, an indexing summary with uploaded-document count, a summary paragraph, and suggested prompt chips "Summarize key claims", "Compare retrieval latency", and "List open limitations" (Source: issue #6).

#### Scenario: Overview reflects active notebook
- **WHEN** a notebook is selected from the header switcher or welcome sidebar
- **THEN** the overview heading shows that notebook's title and the indexing summary reflects its uploaded-document count

### Requirement: Conversation thread and citations
The notebook chat main area SHALL render user messages and assistant responses. An assistant response SHALL show the "Source Book" author label, cited-source count, body content, inline citation chips, a citation preview banner, "Copy" and "Save note" actions, and a grounding summary. Activating a citation chip SHALL update the preview banner with that citation's number and source location (Source: issue #6).

#### Scenario: Citation preview updates
- **WHEN** the user activates citation chip "1" for "Attention Is All You Need.pdf · Section 4 (p. 6)"
- **THEN** the citation preview banner displays "[1] Attention Is All You Need.pdf · Section 4 (p. 6)"

#### Scenario: Assistant response structure is visible
- **WHEN** the notebook chat thread contains an assistant response
- **THEN** it shows the Source Book author label, cited-source count, citation chips, preview banner, "Copy", "Save note", and grounding summary

### Requirement: Notebook chat composer submission
Notebook chat SHALL show a sticky bottom composer with a textarea, "Upload source" action, source count, and "Ask sources" submit button. Submitting a non-empty message SHALL append it to the conversation thread as a user message and clear the textarea; empty or whitespace-only input SHALL NOT append a message (Source: issue #6).

#### Scenario: Submit a chat message
- **WHEN** the user enters a non-whitespace question and activates "Ask sources"
- **THEN** the question is appended to the conversation thread as a user message and the textarea is cleared

#### Scenario: Ignore blank chat submission
- **WHEN** the user activates "Ask sources" with an empty or whitespace-only textarea
- **THEN** no message is added to the conversation thread
