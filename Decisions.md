## GUI instead of Git integration
**Options:** The project description allows a GUI or Git versioning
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
* **Reason:** no pip installs needed
* **Consequence:** easy use for everybody
* **Decision:** Use pathlib for file paths and prevent overwriting existing modules.
* **Alternatives:** using os - outdated
* **Reason:** Support different operating systems and protect existing content.
* **Consequence:** More reliable file handling; duplicate filenames require a new name.
* **Decision:** using UUID for no name modules
* **Alternative: **random numbers generator (random int)
* **Reason:** UUID is less collision prone
* **Consequence:** could create lots of randomly named modules from professors - TBD with REA


