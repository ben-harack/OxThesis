# OxThesis

**OxThesis** is a LaTeX template for an Oxford University thesis, originally published on [the Oxford Echoes blog](https://www.oxfordechoes.com/oxford-thesis-template/).

Feel free to submit issues or push requests here, or comments on the blog post there.  And of course, happy thesis-writing!

---
When writing my thesis in 2014, I was lucky enough to find [a template that Sam Evans adapted](http://evansresearch.org/2010/05/oxford-thesis-latex-template/) for social sciences use based on [the original maths template by Keith Gillow](https://www.maths.ox.ac.uk/members/it/faqs/latex/thesis-class). I wound up making my own modifications, and re-packaged the template for posterity.  This template is distributed under an MIT License with each of their permissions.  It's also worth pointing out that [Danny Price has developed a LyX template](https://github.com/telegraphic/Oxford-LyX-Thesis-Template) based on the maths template as well.

Some of the features of **OxThesis** are:

*Fantastic chapter pages.* The template retains Sam Evans’s use of the [quotchap](https://www.ctan.org/pkg/quotchap?lang=en) and [minitoc](https://www.ctan.org/pkg/minitoc?lang=en) packages to (optionally) include an epigraph and brief table of contents at the beginning of each chapter. I found this a great way to inject a bit of personality into the thesis (via the epigraph) and ensure that my reader wasn’t getting lost (table of contents). My modifications cleaned up some of the spacing, ensuring single-spaced tables and slightly more compact chapter headings.

*Table of Contents refinements.* Careful attention was paid to spacing and page headings in the table of contents as well as other heading sections. This can get tricky in documents using lots of packages. This template also inserts an “Appendices” page (and ToC entry) between chapters and appendices.

*Table of abbreviations.* Many science and engineering theses use lots of abbreviations. Humanities and social sciences theses often need glossaries. While there are some dedicated LaTeX classes that meet these needs in complex cases, I decided to create a simple list environment to handle the routine cases.

*Highlighted corrections.* Most Oxford theses go through a round of corrections, as time-honored a tradition as the viva itself. Minor corrections generally just involve sending a PDF of your revised thesis to your internal examiner. (Major corrections often require a more exacting process.) This class allows you to designate text (or figures, etc) as a correction. You can then toggle between generating a document in which these corrections are highlighted in blue (ideal for sending to your examiner for a quick read-through) and just printing them without any adornment (for generating your final copy).

*Page layout, draft, and spacing options.* In a few keystrokes, you can switch between a double-spaced, single-sided, binding-margin document (ideal for submission), a 1.5-spaced, double-sided document (for your parents’ copy), or a version with equal left and right margins (for submitting as a PDF). An optional draft notice (with date) can be included in the footer — just remember to turn it off before submitting!

*Master’s thesis title page.* Some masters’ degrees require title pages with a candidate number and word count rather than a name and college, to ensure anonymity for the examinees. They also require a statement of authenticity / originality on the title page. This template has a quick option to switch to this master’s submission format. And, just as importantly, it can be turned off when you want to print a version for yourself.

---

## Garfinkel-style variant

This fork is configured to reproduce the look of Ben Garfinkel's DPIR DPhil thesis *Growth and Peace* (2024). Every change is tagged with a `BH variant:` comment so it's easy to see (and revert) what was customised. In short:

* **Title page** now supports a `\subtitle` and `\department`, shows the author *above* the crest, uses a larger (`\huge`) title, and prints a word count on the DPhil page (not just the master's page).
* **Full-colour belted crest** (`figures/beltcrest-color.png`) in place of the navy line-art `beltcrest.pdf`.
* **Computer Modern** fonts (T1/cm-super) instead of Latin Modern — `lmodern` is left out in `ociamthesis.cls`.
* **US Letter** paper, **author-year** citations, and the draft footer / correction highlighting turned off, to match the distributed final copy.
* The separate exam-schools abstract page is commented out so the PDF opens directly on the title page.

Fill in your own details in the "THESIS / TITLE PAGE INFORMATION" block of `Oxford_Thesis.tex`. Build with `latexmk -pdf Oxford_Thesis.tex`.

---
Full details with pictures can still be found at the [Oxford Echoes blog post](https://www.oxfordechoes.com/oxford-thesis-template/).  Feel free to submit push requests or issues.

---


> Written with [StackEdit](https://stackedit.io/).
