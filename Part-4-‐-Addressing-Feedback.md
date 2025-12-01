# Part 4: Project Evaluation & Addressing Feedback

### 1. Response to Previous Feedback
* **CRC Cards:** The modification approach was unconventional but remains consistent with the code.
* **Backlog & Stories:** No negative feedback; previous feedback regarding these items appears fully addressed.

### 2. Design & Planning
* **UML:** Properly detailed with meaningful encapsulation. However, the separation of MVC classes is not distinct enough.
* **Product Backlog:** Utilized correctly. Tracks overall progress and specific user story status effectively. Team assignments are clear.
* **UI Mockups & Storyboards:** There are discrepancies between the documentation and the actual application. Storyboards appear unchanged since Part 2.

### 3. Implementation & Code Quality
* **Demo:** Significant issues noted.
    * Multiple bugs and missing features.
    * Firebase connection failed/unstable.
    * Syntax errors present in the code.
* **Codebase:** File-level code meets clean standards, but the overall project structure is poor. There is residual commented-out code.
* **Documentation:** All model classes are properly documented.

### 4. Testing
* Tests exists but only cover basic scenarios; important edge cases are missing.
* Some tests are commented out, implying they currently fail.

### 5. Team Dynamics
* **Collaboration:** Overall, functional teamwork to some degree, and they seem to be in communication.
* **Process Improvement:** There is a lack of sanity checking to ensure features are functional before the demo.

### 6. Overall Assessment
* About average relative quality, overall comprehensiveness, creativity, attractiveness, and innovation

# Addressed Feedback
In response to the feedback regarding bugs, missing features, and database connection issues during the demo, we have implemented the following critical fixes:

* **Database & Image Stability:**
    * *Feedback:* "Firebase connection wasn’t working properly... missing features."
    * *Resolution:* We have fixed the database integration. Users can now successfully upload, view, and edit event posters and images within the app without connection errors.
<img width="576" height="1156" alt="CleanShot 2025-12-01 at 16 21 01@2x" src="https://github.com/user-attachments/assets/88ce4e8d-ca30-4bd6-af97-8eb4296fda72" />

* **Administrator Features:**
    * *Feedback:* Missing moderation features.
    * Administrators now have full authority to **delete profiles, organizers, and images** from the system as originally planned.
<img width="588" height="1152" alt="CleanShot 2025-12-01 at 16 22 06@2x" src="https://github.com/user-attachments/assets/ef750c00-ba26-4904-af8c-61ee25a9258a" />
<img width="578" height="1106" alt="CleanShot 2025-12-01 at 16 23 20@2x" src="https://github.com/user-attachments/assets/9bdcfd9f-56d4-4831-94e7-9af16e3e9e2d" />


* **Geolocation Implementation:**
    * *Feedback:* Incomplete features.
    * The map functionality is now fully operational, allowing organizers to visualize entrant locations on a map.
<img width="590" height="1060" alt="CleanShot 2025-12-01 at 16 25 22@2x" src="https://github.com/user-attachments/assets/d533d9a5-94b2-47fe-8ad2-3ac113024fb8" />

* **Overall:**
    * *Feedback:* Syntax errors and bugs.
    * We went through the code and ensured all the missing features brought up as feedback have been addressed.
