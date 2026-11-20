# Author Guide

Use this guide to create:

1. a learning module,
2. a course containing one or more modules, and
3. a PDF file.

You do not need programming knowledge. Run the commands in a terminal opened in the project folder.

## Prerequisites

The recommended approach uses Docker. Docker handles the required software and dependencies.

### Windows

1. Install and start [Docker Desktop](https://www.docker.com/products/docker-desktop/).
2. Wait until Docker Desktop reports that Docker is running.
3. Open the project folder in VS Code.
4. Open the terminal using **Terminal → New Terminal**.

### Linux

1. Install Docker Engine and Docker Compose.
2. Start the Docker service.
3. Open the project folder in VS Code.
4. Open the terminal using **Terminal → New Terminal**.

If Docker requires `sudo`, you can use `sudo docker compose ...` as a temporary solution. Docker may also be configured for use by your user account; follow the Docker documentation for Linux.

## Download or open the project

If you do not have the project on your computer yet:

```sh
git clone https://github.com/EwanBisschoff/Software_Engineering_Project_ModularMaterials.git
cd Software_Engineering_Project_ModularMaterials
```

If the project is already downloaded, open its folder and change to it in the terminal.

You are in the correct folder if the following command shows `docker-compose.yml`:

```sh
ls
```

In Windows PowerShell, use:

```powershell
Get-ChildItem
```

Build the Docker images. This may take several minutes the first time:

```sh
docker compose build
```

# Step 1: Create a module

The module generator asks for some information and creates a Markdown file in `Modules/`.

Start it with:

```sh
docker compose run --build --rm module-generator
```

Enter:

- **Module title:** The title of the module.
- **Author:** Your name.
- **Version [1.0]:** Press Enter to use `1.0`, or enter another version.
- **Tags:** Keywords separated by commas.

Example:

```text
Module title: Introduction to Python
Author: Maria Muster
Version [1.0]: 1.0
Tags: Python, Programming, Fundamentals
```

This example creates a file similar to:

```text
Modules/introduction-to-python.md
```

## Edit the module

1. Open the new file in VS Code.
2. Replace the placeholder text below the headings.
3. Use normal Markdown headings and text:

```markdown
## New Heading

A paragraph of text.

- A list item
- Another list item
```

Start a new slide with a separator:

```markdown
---

## New Slide

Content for the new slide.
```

Save the file with **Ctrl+S**.

# Step 2: Create a course

A course is a YAML file in `Courses/`. It contains a title and an ordered list of modules.

## Create a course file

Create a file named `my-course.yaml` in `Courses/`.

In Windows PowerShell:

```powershell
New-Item Courses\my-course.yaml
```

In Linux:

```sh
nano Courses/my-course.yaml
```

Add the following content:

```yaml
title: My Course
modules:
  - id: introduction-to-python
```

Important:

- `title` is the name of the course.
- `id` is the module filename without `.md`.
- Use several entries for several modules.
- Module entries determine the order of the course.

Example with two modules:

```yaml
title: My Course
modules:
  - id: introduction-to-python
  - id: advanced-python-topics
```

You can also reference a module by path:

```yaml
title: My Course
modules:
  - path: ../Modules/introduction-to-python.md
```

The path is relative to the course file. For new courses, `id` is usually simpler.

## Check the course

Check whether all referenced module files exist:

```sh
docker compose run --build --rm course-composer Courses/my-course.yaml
```

A successful check displays the course title and modules in the correct order.

If an error occurs, check:

- the filename spelling,
- whether the file is in `Modules/`,
- whether the `.md` extension is present.

# Step 3: Create a PDF

Create the PDF from the course file:

```sh
docker compose run --build --rm marp Courses/my-course.yaml --renderer local
```

The finished PDF is written to:

```text
output/my-course.pdf
```

The build also creates a combined Markdown file at:

```text
build/my-course.md
```

You normally do not need to edit this intermediate file.

## Test the example course

Test the installation with the existing example:

```sh
docker compose run --build --rm marp
```

The example PDF is written to:

```text
output/shared-assets-and-fhtw-design.pdf
```

# Use images

Store shared images in `Assets/images/`.

Add an image to a module with:

```markdown
![Description](../Assets/images/my-image.png)
```

For a filename containing spaces, use:

```markdown
![Description](<../Assets/images/my image.png>)
```

Supported formats include PNG, JPEG, GIF, WebP and SVG.

If an image is missing, the build reports the missing filename and source module.

# Important folders and files

- `Modules/` — learning modules
- `Courses/` — course YAML files
- `Assets/images/` — shared images
- `Theme/your.css` — shared FHTW theme
- `Templates/module_template.md` — template for new modules
- `build/` — generated combined Markdown files
- `output/` — generated PDF files

# Common commands

## Create a module

```sh
docker compose run --build --rm module-generator
```

## Check a course

```sh
docker compose run --build --rm course-composer Courses/my-course.yaml
```

## Create a PDF

```sh
docker compose run --build --rm marp Courses/my-course.yaml --renderer local
```

## Rebuild Docker images

```sh
docker compose build
```

# Troubleshooting

## Linux reports `permission denied`

Use this as a temporary workaround:

```sh
sudo docker compose run --build --rm marp Courses/my-course.yaml --renderer local
```

For regular use, configure Docker for your user account according to the Docker documentation for Linux.

## A module or course cannot be found

Check:

1. Is the terminal in the project folder?
2. Is the module name spelled correctly?
3. Is the course file in `Courses/`?
4. Is the module file in `Modules/`?
5. Does the course filename end in `.yaml`?
6. Does the module filename end in `.md`?

## The generator refuses to overwrite a module

The generator does not overwrite an existing file. Use a different module title or rename the existing file.

## A PDF is not created

Check the course first:

```sh
docker compose run --build --rm course-composer Courses/my-course.yaml
```

Then check all image references and run the PDF command again:

```sh
docker compose run --build --rm marp Courses/my-course.yaml --renderer local
```

# Quick workflow

```sh
# 1. Create a module
docker compose run --build --rm module-generator

# 2. Edit the module in Modules/

# 3. Create and check the course file in Courses/
docker compose run --build --rm course-composer Courses/my-course.yaml

# 4. Create the PDF
docker compose run --build --rm marp Courses/my-course.yaml --renderer local

# 5. Open the PDF in output/
```
