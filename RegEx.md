- The one thing PERL does great is regexes - they're practically built in to the language.  The dominant form of regexes out there now is PCRE - Perl Compatible Regular Expressions
- but if all you need to do is regexs/string manipulation and text I/O, then perl is an excellent choice
- [Ragel State Machine Compiler](http://www.colm.net/open-source/ragel/)
- Perl: evolved out of awk, sed, C, and a few others older languages
- Master Regular Expression Architecture and Design Approach to get to desired output
- GNU `sed (stream editor)` (C 1974) regex are compatible with Perl. `sed 's/regexp/replacement/g' inputFileName > outputFileName`. Under Unix, sed is often used as a filter in a pipeline. In-place editing `sed -i 's/abc/def/' fileName
`
- `TCL` originally from Tool Command Language
- [Comparison of regular expression engines](https://en.wikipedia.org/wiki/Comparison_of_regular_expression_engines)
- [RegEx and Automata](https://swtch.com/~rsc/regexp/regexp1.html)
- Python compiles regex are nearly 2x as fast as non-compiled variants. [Tests](https://stuffivelearned.org/doku.php?id=programming:general:phpvspythonvsperl)
- Benchmark yourself. Big file (1GB data) parse it using various approach (interpolated vs compiled) with various languages
- Draw using GraphViz/ GNUPlot
- [Tests](http://opennomad.com/content/performance-different-scripting-languages-shell-v-perl-v-python-v-ruby)

#### AWK
- `awk`1977. Interpreted programming language designed for text processing and typically used as a data extraction and reporting tool.
- Like most UNIX utilities, AWK is line oriented.
- Also, unlike the shell (and PERL) AWK does not evaluate variables within strings
- http://www.grymoire.com/Unix/Awk.html
- http://www.cyberciti.biz/faq/bash-scripting-using-awk/





TIPS
- Don't use a regex if there are parsers.
- [RegEx practices and Tools](http://blog.codinghorror.com/regular-expressions-now-you-have-two-problems/)
- [High scale text processing](https://grymoire.wordpress.com/)