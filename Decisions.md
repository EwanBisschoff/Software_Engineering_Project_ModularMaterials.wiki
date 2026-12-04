## GUI instead of Git integration
**Alternatives:** Implementing a Git integration

**Decision:** GUI

**Reason:** Lecturers can use the tool without knowing Git or the command line

**Consequence:** Advanced Git features (affected-course detection, version pinning) are not implemented

## Docker for the toolchain
**Alternatives:** Setup script for each operating system, have this solution only work on one OS

**Decision:** Docker

**Reason:** Same Marp, fonts and Python version everywhere, so the PDFs look identical on Windows, macOS and Linux

**Consequence:** Users need Docker install

## GitHub as Project Management Tool 
**Alternatives:** Azure DevOps

**Decision:** GitHub

**Reason:** Code, issues, user stories, project board and wiki are in one place, so we can see everything relevant to the project at a glance. We also don't have to switch between tools or keep two systems in sync.

**Consequence:** Epics and story points are not built-in concepts in GitHub, so we model them with labels (`E1`, `sp-5`) and milestones (one per sprint).

## Using an individual Dockerfile
**Alternatives:** Using an already existing image

**Decision:** Creating an own dockerfile

**Reason:** There is no existing image for all of our needs

**Consequence:** Dockerfile created

* ## Decisions in create_modules.py
* **Decision:** using standard python libraries
* Reason: no pip installs needed
* Consequence: easy use for everybody
* **Decision:** Use pathlib for file paths and prevent overwriting existing modules.
* Alternatives: using os - outdated
* Reason: Support different operating systems and protect existing content.
* Consequence: More reliable file handling; duplicate filenames require a new name.
* **Decision:** using UUID for no name modules **TBD with REA**
* Alternative: random numbers generator (random int)
* Reason: UUID is less collision prone
* Consequence: could create lots of randomly named modules from professors

## PDF generation from course manifest – US-2.1

**Alternatives:** Manually combine Markdown files and generate the PDF separately.

**Decision:** Use a YAML course manifest and a Python script (`build_course.py`) to automatically generate the course PDF.

**Reason:** The manifest defines which Markdown modules belong to a course and in which order. The script reads the manifest, combines the selected modules and uses Marp via Docker to generate the PDF.

**Consequence:** Courses can be generated automatically from reusable Markdown modules. The generated PDF is stored in the `output` folder.


## FHTW Theme and Layout – US-3.1 / US-3.2

**Decision:** Use an FHTW-style theme for the generated study materials and support reusable layout classes.

**Reason:** The generated PDFs should have a consistent FHTW design and support different layouts.

**Implementation:**
- Added FHTW image/logo
- Added automatic page numbers
- Added automatic "All Titles" overview
- Added two-column layout using the `.columns` CSS class
- Tested PDF generation successfully with Marp


## Decisions in UI Server

- **Decision:** Use only Python standard libraries for the UI server (`http.server` + HTML rendering).
- **Alternatives:** Flask, FastAPI, or another web framework.
- **Reason:** No extra pip installs are required for users in Docker-first usage.
- **Consequence:** Easy setup and low maintenance, but fewer framework features.

- **Decision:** Keep the UI as a thin layer on top of existing scripts (`create_module.py`, `import_module.py`, `compose_course.py`, `build_course.py`).
- **Alternatives:** Re-implement script logic directly in the UI backend.
- **Reason:** Avoid duplicated logic and keep CLI and UI behavior consistent.
- **Consequence:** More reliable behavior, but the UI depends on stable script interfaces.

- **Decision:** Use a three-column layout:
- Left: action list
- Center: one form shown per selected action
- Right: live lists of available modules and courses
- **Alternatives:** Show all forms at once on one page.
- **Reason:** Better focus, less visual clutter, and faster navigation.
- **Consequence:** Cleaner UX, but requires small client-side JavaScript for panel switching.

- **Decision:** Read module and course files dynamically on each page render.
- **Alternatives:** Static list or cached list.
- **Reason:** Always reflects current repository state without manual sync.
- **Consequence:** Slight overhead per request, acceptable for local usage.

- **Decision:** Docker-first UI operation for Windows and Linux.
- **Alternatives:** Local Python/Node setup per user machine.
- **Reason:** Consistent cross-platform behavior and simpler onboarding.
- **Consequence:** Docker is mandatory, and first build can take longer.