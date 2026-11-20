The requirements where collected by the team in serveral meetings with the client Rea Sutter. Here are our notes:

# 1. Project Idea and Scope
The project “Modularised Materials Creation” aims to provide a single source of truth for modular study materials. Study materials are stored as Markdown modules and can be reused and combined to generate PDFs with Marp. Formatting is handled with CSS and can be adapted to FHTW CI guidelines.
*  • Technologies/topics named in the project description: scripting (Python or another language), Markdown, CSS and Git/GUI.
*     • The project can focus on either a GUI or Git integration; the team selected the GUI path.
*     • GitHub is still used for source code, issues, backlog items, sprints and project management.
*     • The goal is a suite of scripts that streamlines the creation and reuse of study materials.

# 2. Requirements
2.1 Content and PDF Generation
* • Markdown files/modules can be combined in a defined order.
*     • A YAML course manifest can define the course title and the modules/order.
*     • A script collects relevant ## headings and creates an automatic title/overview slide.
*     • A title page is generated automatically.
*     • Required --- slide separators are inserted so Marp creates slides correctly.
*     • Pagination/page numbers are added automatically.
*     • Header and footer information can be generated/configured consistently.
*     • Markdown content is converted to PDF with Marp.
*     • The configured CSS theme is applied to the generated PDF.
*     • The generated PDF is stored in the output folder and can be returned/accessed through the GUI.
2.2 CSS / Marp Template
*     • Use CSS for FHTW-oriented styling.
*     • Support a two-column layout using a structure such as <div class="columns">.
*     • Support centered images.
*     • Support image resizing.
*     • Add pagination and footer/theme styling.
*     • Keep the reusable layout/design in the CSS/template rather than duplicating it in each content module.
2.3 GUI / Frontend
*     • Display available Markdown files.
*     • Allow selection of one or more Markdown files.
*     • Allow selected files/modules to be reordered.
*     • Open a selected Markdown file and show its text for editing.
*     • Save edited Markdown content.
*     • A file editor/live preview may use an external editor/library.
*     • Provide a save/snapshot action.
*     • Request a combined Markdown preview and PDF generation.
*     • Provide access to the generated PDF.
*     • The interface should be responsive.
*     • Frontend/backend communication should send only the information needed for the requested action.
2.4 Backend / API
*     • Read and save Markdown files from the file system.
*     • Combine selected Markdown modules in the chosen order.
*     • Find ## headings and create an “All Titles” slide.
*     • Add Marp front matter, title page, pagination, footer, class and slide separators.
*     • Call Marp to generate the PDF.
*     • Define the information exchanged between frontend and backend through API endpoints.
2.5 Not Included in the Chosen GUI Path
*     • Full Git/GitLab integration as application functionality.
*     • Git/GitLab pipeline/actions for the product workflow.
*     • Full Git push backend.
*     • A database is not a confirmed mandatory requirement; the provided material also allows a file-system approach.