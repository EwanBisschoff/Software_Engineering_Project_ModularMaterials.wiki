Dokumentation by Fatma

# Modular Materials — Project Documentation
Consolidated from the provided project files, our meeting notes with client Rea Sutter, interal screenshots and notes.
## 1. Project Idea and Scope
The project “Modularised Materials Creation” aims to provide a single source of truth for modular study materials. Study materials are stored as Markdown modules and can be reused and combined to generate PDFs with Marp. Formatting is handled with CSS and can be adapted to FHTW CI guidelines.
- Technologies/topics named in the project description: scripting (Python or another language), Markdown, CSS and Git/GUI.
- The project can focus on either a GUI or Git integration; the team selected the GUI path.
- GitHub is still used for source code, issues, backlog items, sprints and project management.
- The goal is a suite of scripts that streamlines the creation and reuse of study materials.
## 2. Requirements
### 2.1 Content and PDF Generation
- Markdown files/modules can be combined in a defined order.
- A YAML course manifest can define the course title and the modules/order.
- A script collects relevant ## headings and creates an automatic title/overview slide.
- A title page is generated automatically.
- Required --- slide separators are inserted so Marp creates slides correctly.
- Pagination/page numbers are added automatically.
- Header and footer information can be generated/configured consistently.
- Markdown content is converted to PDF with Marp.
- The configured CSS theme is applied to the generated PDF.
- The generated PDF is stored in the output folder and can be returned/accessed through the GUI.
### 2.2 CSS / Marp Template
- Use CSS for FHTW-oriented styling.
- Support a two-column layout using a structure such as <div class="columns">.
- Support centred images.
- Support image resizing.
- Add pagination and footer/theme styling.
- Keep the reusable layout/design in the CSS/template rather than duplicating it in each content module.
### 2.3 GUI / Frontend
- Display available Markdown files.
- Allow selection of one or more Markdown files.
- Allow selected files/modules to be reordered.
- Open a selected Markdown file and show its text for editing.
- Save edited Markdown content.
- A file editor/live preview may use an external editor/library.
- Provide a save/snapshot action.
- Request a combined Markdown preview and PDF generation.
- Provide access to the generated PDF.
- The interface should be responsive.
- Frontend/backend communication should send only the information needed for the requested action.
### 2.4 Backend / API
- Read and save Markdown files from the file system.
- Combine selected Markdown modules in the chosen order.
- Find ## headings and create an “All Titles” slide.
- Add Marp front matter, title page, pagination, footer, class and slide separators.
- Call Marp to generate the PDF.
- Define the information exchanged between frontend and backend through API endpoints.
### 2.5 Not Included in the Chosen GUI Path
- Full Git/GitLab integration as application functionality.
- Git/GitLab pipeline/actions for the product workflow.
- Full Git push backend.
- A database is not a confirmed mandatory requirement; the provided material also allows a file-system approach.
## 3. Requirements Engineering Documentation
The Wiki should contain requirements documentation and requirements-engineering documentation. The documented requirements cover the modular Markdown workflow, PDF generation, CSS/Marp formatting, GUI functions, backend/API responsibilities and the chosen GUI path.
## 4. Analysis
The provided material describes the following flow:
Markdown modules → course/YAML manifest → Python build script → combined Markdown → Marp + CSS → generated PDF
- The manifest defines which modules belong to a course and their order.
- The build process combines the selected modules.
- The build process can extract ## headings and generate the overview/title list.
- Marp converts the processed Markdown into the PDF.
- CSS controls the visual layout, including columns, images, pagination and footer/theme styling.
## 5. Design / Architecture – What, How and Why
### 5.1 What
- Reusable Markdown modules contain the study material.
- Course manifests define module selection and order.
- Python scripts automate module/course processing.
- Marp generates PDFs.
- CSS provides reusable visual styling.
- The GUI is intended for non-technical users to select, order, edit, preview and export material.
### 5.2 How
- The frontend communicates with a Python backend/API.
- The backend works with Markdown files, combines them and prepares the content for Marp.
- Marp uses the CSS theme and creates the final PDF.
- The current project materials also use Docker/start instructions to make the workflow runnable.
### 5.3 Why
- A modular single source of truth avoids copying the same material into multiple courses.
- Text-based Markdown can be reused and versioned.
- CSS separates content from formatting.
- Marp provides Markdown-to-PDF generation.
- The GUI path is intended to make the workflow usable for less technical lecturers.
### 6. Definition of Ready (DoR)
DoR is listed as required Wiki documentation in the provided project notes. No separate, final DoR checklist was supplied in the materials used for this document. (added in wiki)
### 7. Definition of Done (DoD)
DoD is listed as required Wiki documentation in the provided project notes. No separate, final DoD checklist was supplied in the materials used for this document. (added in wiki)

