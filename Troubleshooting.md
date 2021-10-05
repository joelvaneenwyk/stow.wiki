# Documentation

## "I can't find file `texinfo.tex'"

This means that one of the `TeX` tools is unable to find `texinfo.tex` so it fails. There is not one answer for this issue as it depends on the tools being used. Most tools read `TEXINPUTS` environment variable and try to find it there. Some tools, however, like pdf2tex do not use that environment variable on Windows so that solution does not work. In those cases, you can specify a local path using dot-slash `./` in the `\input` references to fix them.

Useful resources:

* [Preparing for TeX (GNU Texinfo 6.8)](https://www.gnu.org/software/texinfo/manual/texinfo/html_node/Preparing-for-TeX.html)
* [texlive - Definition of the TEXINPUTS variable - TeX - LaTeX Stack Exchange](https://tex.stackexchange.com/questions/93712/definition-of-the-texinputs-variable)
* [environmental.pdf](https://www2.ph.ed.ac.uk/~wjh/tex/documents/environmental.pdf).

## "texinfo.tex appears to be broken"

This one can happen when running `texi2dvi` when not using the `--expand` option. It generates a simple texi file and attempt to generate a document from it. However, if dot `.` is not in your `PATH` then this will fail.

## Resources

* [Texinfo (automake)](https://www.gnu.org/software/automake/manual/html_node/Texinfo.html)
* [VPATH Builds (automake)](https://www.gnu.org/software/automake/manual/html_node/VPATH-Builds.html)
* [Checking the Distribution (automake)](https://www.gnu.org/software/automake/manual/html_node/Checking-the-Distribution.html)
* [DESTDIR (GNU Coding Standards)](https://www.gnu.org/prep/standards/html_node/DESTDIR.html)