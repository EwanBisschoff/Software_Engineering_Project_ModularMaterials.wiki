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