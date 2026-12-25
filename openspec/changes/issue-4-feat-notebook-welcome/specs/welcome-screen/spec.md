## ADDED Requirements

### Requirement: Dedicated welcome screen
The system SHALL provide a dedicated welcome screen in the client application for users entering the welcome experience.

#### Scenario: Welcome screen is displayed
- **WHEN** a user reaches the application's welcome entry point
- **THEN** the system displays the dedicated welcome screen and does not display the default scaffold template welcome content.

### Requirement: Welcome screen follows the Stitch design reference
The system SHALL implement the welcome screen layout, sections, visible copy, and visual states according to the Google Stitch design reference at `https://stitch.google.com/projects/17737995589551169866`.

#### Scenario: Layout matches the reference
- **WHEN** the welcome screen is rendered
- **THEN** its sections and visual hierarchy match the referenced Stitch screen.

#### Scenario: Copy matches the reference
- **WHEN** the welcome screen is rendered
- **THEN** its visible copy matches the referenced Stitch screen.
