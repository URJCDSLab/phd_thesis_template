# PhD thesis template

This repository is an opinionated template for writing a PhD Thesis. It has been created by Emilio López Cano (@emilopezcano). Please send comments to improve the template to emilio.lopez@urjc.es, or just file an issue in the repository.

This README, and the repository itself, is work in progress. The following are, for the moment, just notes of the author while building the template.

## Reproducible research

This template encourages the use of reproducible research techniques. Importantly, through the use of environments, embedded code, and access to data (either in the own repository or in other data repositories).

The author is quite biased towards R, and hence the template. Instructions and hints for other languages such as Python can be clearly improved.

## Language

The template is designed for an English writing. To be Decided how to manage other languages:

- Branches?
- Completely new repository?

Programming languages: also looking for best approach: now "merging" R and Python.

## Structure

NOTE: Check how to include list of figures and tables. For the moment, with LaTeX commands in acronyms.qmd for the pdf.

### Mandatory files and folders

* 📄 `_quarto.yml`: Contains the metadata of the quarto project.

* 📄 `index.qmd`: Contains the foreword of the book.

* 📁 `parts/`: For the parts of the book.

* 📁 `chapters/`: For the chapters of the book.


### Optional files and folders

* 📁 `appendices/`: For the appendices of the book, if any.

* 📁 `_slides/`. This folder can be used for having the PhD dissertation slides in the same repository. In this template, a simple structure is also provided.

### Ignored but important files

* `docs`. This is the folder in which the thesis book is rendered. If GiHub pages is activated and appropriate configured, an html version of the PhD thesis will be publicly available.

* [R] `.Renviron`. File to store environment variables such as local paths or database connection details. If it contains secrets, it must be kept ignored.

* [Python] TBC

## Other authors' examples

* [Quarto PhD Data Science Thesis Template: Edinburgh University](https://github.com/james-d-h/quarto-phd-thesis)

## References and documentation

* [Quarto documentation](https://quarto.org/docs/guide/)

