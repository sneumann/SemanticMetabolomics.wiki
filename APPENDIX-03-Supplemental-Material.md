##Supplemental material

###Competency Questions
We currently have a list of [competency questions](https://github.com/sneumann/SemanticMetabolomics/wiki/Competency-Questions) in this wiki, which are being worked on.

###Links and Tools
General:
http://semanticweb.org/wiki/Tools 
http://www.w3.org/wiki/SemanticWebTools 
http://wifo5-03.informatik.uni-mannheim.de/latc/toollibrary/ 
http://haystack.csail.mit.edu/ 

RDFizers:
http://simile.mit.edu/wiki/RDFizers

From XML & XHTML to RDF:
GRDDL - Gleaning Resource Descriptions from Dialects of Languages. A mechanism for getting RDF data out of XML and XHTML documents using explicitly associated transformation algorithms, typically represented in XSLT. 

Semantic Web Search Engines:
http://www.w3.org/wiki/TaskForces/CommunityProjects/LinkingOpenData/SemanticWebSearchEngines 

Open Linked Data Browsers:
http://www.w3.org/wiki/TaskForces/CommunityProjects/LinkingOpenData/SemWebClients 
http://notes.3kbo.com/linked-data-browsers
http://sites.tufts.edu/liam/2014/03/22/browsers/ 
http://ode.openlinksw.com/
http://munkapad.sztaki.hu/lodmilla/
http://simile.mit.edu/wiki/Piggy_Bank

Validators:
RDF Validator:
http://www.w3.org/RDF/Validator/
LOD Validators:
VAPOUR: http://validator.linkeddata.org/vapour
Checks whether semantic web data is correctly published according to the current best practices, as defined by the Linked Data principles, the Best Practice Recipes and the Cool URIs. 

###Literature References:
http://tomheath.com/papers/bizer-heath-berners-lee-ijswis-linked-data.pdf

Erwin Folmer, Paul Oude Luttighuis and Jos van Hillegersberg: [Do semantic standards lack quality? A survey among 34 semantic standards.](http://link.springer.com/article/10.1007%2Fs12525-011-0058-y) Electronic Markets. Volume 21, Number 2 (2011), 99-111. DOI: 10.1007/s12525-011-0058-y.

##Export Github Wiki as PDF / Latex / OpenOffice**

  http://stackoverflow.com/questions/18759738/effortless-export-from-github-wiki

We should use a tool named [pandoc](http://johnmacfarlane.net/pandoc/) for this question. Pandoc provides a lot of different text conversions. It is possible to convert github-markdown to:  

`    asciidoc, beamer, context, docbook, docx, dokuwiki, dzslides,`
    `epub, epub3, fb2, haddock, html, html5, icml, json, latex, man,`
    `markdown, markdown_github, markdown_mmd, markdown_phpextra,`
    `markdown_strict, mediawiki, native, odt, opendocument, opml,`
    `org, pdf*, plain, revealjs, rst, rtf, s5, slideous, slidy,`
    `texinfo, textile`  

The pdf output is generated with latex. Keeping in mind that it is maybe required to edit the wiki, we should use one of the following outputs:
* latex
    * this will not work out of the box: we have to edit the document because the header and so on are missing; there are maybe problems with the input encoding
* rtf
    * very simple but most compatible; does not look very pretty
* odt
    * we should prefer this as backup solution if we can not build the latex output without errors

Steps to convert:  

1. download the wiki just as a normal git repository:  
`     git clone https://github.com/sneumann/SemanticMetabolomics.wiki.git`  
2. run pandoc on all files, e.g. for pdf output:  
`     pandoc -f markdown_github -t latex -o test.pdf *.md`  
3. use this simple script to covert the pages into subdocuments which can be included in tex or lyx

```Bash
#!/bin/bash
for f in `ls -1 *.md`;

do
file=${f%.*}
echo ${file}
sed -e 's/sparql/sql/' ${file}.md \
| sed -e 's|https://raw.githubusercontent.com/sneumann/SemanticMetabolomics/master/||'\
| pandoc -f markdown_github -t latex --filter pandoc-fignos \
| sed -e 's/\\\$/\$/' > ${file}.tex
done
```
4. Use this header to build the whole document. It shrink images to the maximal page width and height and uses makros for syntax highlighting (it also includes necessary packages for pandoc latex documents).

```latex
\usepackage{ifxetex,ifluatex}
\usepackage{fixltx2e} % provides \textsubscript
\ifnum 0\ifxetex 1\fi\ifluatex 1\fi=0 % if pdftex
  \usepackage[T1]{fontenc}
  %\usepackage[utf8]{inputenc}
\else % if luatex or xelatex
  \ifxetex
    \usepackage{mathspec}
    \usepackage{xltxtra,xunicode}
  \else
    \usepackage{fontspec}
  \fi
  \defaultfontfeatures{Mapping=tex-text,Scale=MatchLowercase}
  \newcommand{\euro}{€}
\fi
% use upquote if available, for straight quotes in verbatim environments
\IfFileExists{upquote.sty}{\usepackage{upquote}}{}
% use microtype if available
\IfFileExists{microtype.sty}{%
\usepackage{microtype}
\UseMicrotypeSet[protrusion]{basicmath} % disable protrusion for tt fonts
}{}
\usepackage{color}
\usepackage{fancyvrb}
\newcommand{\VerbBar}{|}
\newcommand{\VERB}{\Verb[commandchars=\\\{\}]}
\DefineVerbatimEnvironment{Highlighting}{Verbatim}{commandchars=\\\{\}}
% Add ',fontsize=\small' for more characters per line
\newenvironment{Shaded}{}{}
\newcommand{\KeywordTok}[1]{\textcolor[rgb]{0.00,0.44,0.13}{\textbf{{#1}}}}
\newcommand{\DataTypeTok}[1]{\textcolor[rgb]{0.56,0.13,0.00}{{#1}}}
\newcommand{\DecValTok}[1]{\textcolor[rgb]{0.25,0.63,0.44}{{#1}}}
\newcommand{\BaseNTok}[1]{\textcolor[rgb]{0.25,0.63,0.44}{{#1}}}
\newcommand{\FloatTok}[1]{\textcolor[rgb]{0.25,0.63,0.44}{{#1}}}
\newcommand{\CharTok}[1]{\textcolor[rgb]{0.25,0.44,0.63}{{#1}}}
\newcommand{\StringTok}[1]{\textcolor[rgb]{0.25,0.44,0.63}{{#1}}}
\newcommand{\CommentTok}[1]{\textcolor[rgb]{0.38,0.63,0.69}{\textit{{#1}}}}
\newcommand{\OtherTok}[1]{\textcolor[rgb]{0.00,0.44,0.13}{{#1}}}
\newcommand{\AlertTok}[1]{\textcolor[rgb]{1.00,0.00,0.00}{\textbf{{#1}}}}
\newcommand{\FunctionTok}[1]{\textcolor[rgb]{0.02,0.16,0.49}{{#1}}}
\newcommand{\RegionMarkerTok}[1]{{#1}}
\newcommand{\ErrorTok}[1]{\textcolor[rgb]{1.00,0.00,0.00}{\textbf{{#1}}}}
\newcommand{\NormalTok}[1]{{#1}}
\ifxetex
  \usepackage[setpagesize=false, % page size defined by xetex
              unicode=false, % unicode breaks when used with xetex
              xetex]{hyperref}
\else
  \usepackage[unicode=true]{hyperref}
\fi
\hypersetup{breaklinks=true,
            bookmarks=true,
            pdfauthor={},
            pdftitle={},
            colorlinks=true,
            citecolor=blue,
            urlcolor=blue,
            linkcolor=magenta,
            pdfborder={0 0 0}}
\urlstyle{same}  % don't use monospace font for urls
\setlength{\parindent}{0pt}
\setlength{\parskip}{6pt plus 2pt minus 1pt}
\setlength{\emergencystretch}{3em}  % prevent overfull lines
\setcounter{secnumdepth}{0}

\usepackage{graphicx}
\makeatletter
\def\maxwidth{\ifdim\Gin@nat@width>\linewidth\linewidth\else\Gin@nat@width\fi}
\def\maxheight{\ifdim\Gin@nat@height>\textheight\textheight\else\Gin@nat@height\fi}
\makeatother
% Scale images if necessary, so that they will not overflow the page
% margins by default, and it is still possible to overwrite the defaults
% using explicit options in \includegraphics[width, height, ...]{}
\setkeys{Gin}{width=\maxwidth,height=\maxheight,keepaspectratio}
```
