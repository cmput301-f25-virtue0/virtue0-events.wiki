This page contains the feedback we received for part 2 of the project.
# Feedback for part 2

### Overview
- **Project Backlog:** OK ✅
- **Storyboard:** OK ✅

### CRC Cards Feedback
The CRC cards require revision to shift from abstract concepts to concrete implementation details.

**1. Class Structure & MVC**
- **Current Issue:** The cards currently represent abstract ideas of entities rather than the actual classes to be implemented.
- **Requirement:** Classes must be designed based on the **MVC (Model-View-Controller)** paradigm.

**2. Responsibilities**
- **Current Issue:** Because the classes are too abstract, the listed responsibilities are currently inaccurate.
- **Correction:** Ensure responsibilities align with the class type (Model, View, or Controller).
    - *Example:* An `Entrant` model should not have the responsibility to "scan a QR code." Instead, it should request a Controller class to handle that action.

**3. Collaborators**
- **Current Issue:** Many cards list collaborators that do not meet the strict criterion of being *required* to fulfill a responsibility.
- **Correction:** List **only** the specific classes that the former class needs to interact with to perform its duties.
    - *Example:* Review the `Entrant` card for unnecessary collaborators.


# Addressing the Feedback
### Overview 
Regarding the CRC feedback, we reviewed our cards to ensure they reflect system responsibilities rather than just user stories. 
We kept the domain names and major classes the same for traceability to our Storyboard, and these cards now represent the controller logic within our MVC structure.

- Responsibilities have been fixed to include only classes it needs to interact with to perform its task, particularly for the entrant class
- Responsibilities under Organizer (Like 'Run lottery' and 'Generate QR code') refer to the backend logic required to execute these tasks, not just the human action. 