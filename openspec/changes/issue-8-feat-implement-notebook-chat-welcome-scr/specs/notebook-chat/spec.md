# Spec Delta

## Purpose
The `notebook-chat` capability lets users start or open a research notebook, view its uploaded sources, and chat with AI grounded in those sources, with a Welcome screen as the entry point. All content and interactions are static/client-side only; no server-side functionality is in scope.

## ADDED Requirements

### Requirement: welcome-screen
The system SHALL render a Welcome screen ("Source Book — Notebooks & Welcome") with the heading "Start a new research notebook" and the subcopy "Upload documents to begin a source-grounded conversation, or pick an existing notebook from the sidebar."

#### Scenario: welcome heading and subcopy are shown
- **WHEN** a user opens the Welcome screen
- **THEN** the heading "Start a new research notebook" and the subcopy are visible

### Requirement: welcome-quick-actions
The system SHALL provide two quick action cards on the Welcome screen: "Upload documents" (described as PDF, Markdown, DOCX, or plain text files) and "Add web URL or notes" (described as index articles, papers, or copied excerpts).

#### Scenario: quick action cards are present
- **WHEN** a user views the Welcome screen
- **THEN** the "Upload documents" and "Add web URL or notes" cards are visible with their descriptions

### Requirement: welcome-composer
The system SHALL provide a Welcome chat composer with a textarea (placeholder "Upload a source or ask a question to start a fresh notebook…"), an "Upload source" button, an AI model selector defaulting to "Gemini 2.5 Pro" (options: Gemini 2.5 Pro, Gemini 2.5 Flash, Claude 3.7 Sonnet, GPT-4o), and a "Start chat" button.

#### Scenario: welcome composer fields and controls render
- **WHEN** a user views the Welcome screen
- **THEN** the composer textarea, upload source button, model selector showing "Gemini 2.5 Pro", and "Start chat" button are present

### Requirement: welcome-starter-prompts
The system SHALL show suggested starter prompt chips "Summarize a research paper", "Compare two PDFs", and "Extract key citations"; clicking a chip writes its label into the welcome composer textarea and focuses it.

#### Scenario: starter chip fills composer
- **WHEN** a user clicks a starter prompt chip
- **THEN** the chip's label appears in the welcome composer textarea and the textarea is focused

### Requirement: notebooks-sidebar
The system SHALL render a notebooks sidebar listing existing notebooks (each with name, source count, and recency), a "New notebook" button, and a "Search notebooks" filter input, plus a footer summary (e.g. "5 notebooks · 21 indexed sources").

#### Scenario: notebooks list and controls render
- **WHEN** a user views the Welcome screen
- **THEN** the notebooks sidebar shows the notebook list, "New notebook" button, search input, and footer summary

### Requirement: notebook-chat-header
The system SHALL render a Notebook Chat header with the "Source Book" brand, a notebook switcher combobox (active notebook title plus source count badge), a theme selector (Light / Dark / System), and a "Share" button.

#### Scenario: chat header controls render
- **WHEN** a user opens a notebook chat
- **THEN** the brand, notebook switcher with active notebook and source count, theme selector, and Share button are visible

### Requirement: sources-sidebar
The system SHALL render a sources sidebar listing uploaded sources (each with checkbox, file icon, name, and type/size), a select-all row showing "<n> / <n>", a "Search sources" filter, an "Upload source" button, and a grounding status footer (e.g. "3 sources active for AI grounding").

#### Scenario: sources list and selection counters render
- **WHEN** a user opens a notebook chat with sources
- **THEN** each source is listed with a checkbox, and the footer/badge/composer reflect the selected source count

### Requirement: source-selection-counters
The system SHALL update the selected source count across the sidebar footer ("<n> sources active for AI grounding"), header source badge, composer ("<n> sources active"), and chat input placeholder whenever sources are selected or deselected, including via select-all.

#### Scenario: selection updates counters everywhere
- **WHEN** a user checks or unchecks a source checkbox or uses select-all
- **THEN** the source count updates in the sidebar footer, header badge, composer, and chat input placeholder

### Requirement: chat-conversation
The system SHALL render a scrollable conversation area containing a Notebook Overview Card (notebook heading, indexing subcopy, description, suggested prompt chips) and AI response messages with grounded answer text, citation chips, a citation preview banner, response footer actions (Copy, Save note), and a grounding line (e.g. "Grounded in 2 of 3 sources").

#### Scenario: conversation area and AI response render
- **WHEN** a user views a notebook chat conversation
- **THEN** the overview card and an AI response with citations, preview banner, footer actions, and grounding line are visible

### Requirement: chat-composer
The system SHALL render a sticky chat composer with a textarea (placeholder "Ask about your <n> selected sources…"), an "Upload source" button, a source count ("<n> sources active"), and an "Ask sources" submit button; submitting appends a user message bubble to the thread and clears the textarea.

#### Scenario: chat submit appends user message
- **WHEN** a user types in the chat composer and clicks "Ask sources"
- **THEN** a user message bubble is appended to the conversation thread and the textarea is cleared

### Requirement: source-upload-modal
The system SHALL provide an upload source modal with a file drop zone accepting PDF, DOCX, TXT, or Markdown up to 25 MB, a "Cancel" button, and a confirm action ("Open notebook" on Welcome / "Add sample paper" on Notebook Chat).

#### Scenario: upload modal accepts supported files
- **WHEN** a user opens the upload source modal and chooses a PDF, DOCX, TXT, or MD file under 25 MB
- **THEN** the file is accepted and the confirm action is enabled

### Requirement: theme-selector
The system SHALL provide a theme selector (Light / Dark / System) that applies light or dark surface colors and persists the choice to localStorage.

#### Scenario: theme selection applies and persists
- **WHEN** a user selects Dark theme
- **THEN** dark surface colors are applied and the choice is persisted to localStorage

### Requirement: static-data-only
The system SHALL render all notebooks, sources, models, starter prompts, and AI response content from static data and SHALL NOT call any server-side API or perform real file parsing/indexing.

#### Scenario: no server calls are made
- **WHEN** a user interacts with the Welcome or Notebook Chat screens
- **THEN** no request is sent to a server and all content comes from static data
