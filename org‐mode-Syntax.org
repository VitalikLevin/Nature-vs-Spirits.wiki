** Headings

* Level 1

#+NAME: lvl1
#+BEGIN_SRC org
  * Heading One
#+END_SRC

** Level 2

#+NAME: lvl2
#+BEGIN_SRC org
  ** Heading Two
#+END_SRC

*** Level 3

#+NAME: lvl3
#+BEGIN_SRC org
  *** Heading Three
#+END_SRC

**** Level 4

#+NAME: lvl4
#+BEGIN_SRC org
  **** Heading Four
#+END_SRC

***** Level 5

#+NAME: lvl5
#+BEGIN_SRC org
  ***** Heading Five
#+END_SRC


****** Level 6

#+NAME: lvl6
#+BEGIN_SRC org
  ****** Heading Six
#+END_SRC

** Something bold
*Must be bold*

#+BEGIN_SRC org
  *Test value*
#+END_SRC

** Something italic
/Must be italic/

#+BEGIN_SRC org
  /Test value/
#+END_SRC

** Something deleted
+I have done this task+

#+BEGIN_SRC org
  +Test value+
#+END_SRC

** Monospace
=It is verbatim= and ~this is code string~.

#+BEGIN_SRC org
  =Text exported as-is= and ~test value~.
#+END_SRC

** Instead of ~<sub>~ and ~<sup>~
Q_{n} = I^{2} x R x t


#+BEGIN_SRC org
  The ^{superscript} can't beat _{subscript}.
#+END_SRC

** Blockquote
#+BEGIN_QUOTE
=Intel Pentium= sounds like a name for a toothpaste. --- Random man in 1993
#+END_QUOTE

#+NAME: quote
#+BEGIN_SRC org
  #+BEGIN_QUOTE
  I invented the PS2 --- one of phrases from Grand Theft Auto III
  #+END_QUOTE
#+END_SRC

** Links

[[https://duckduckgo.com]]

#+BEGIN_SRC org
  [[https://vitaliklevin.github.io/]]
#+END_SRC

[[https://orgmode.org/org.html][The Org Manual]]

#+BEGIN_SRC org
  [[https://vitaliklevin.github.io/picofmonth/][Many pictures with a funny worm]]
#+END_SRC

** Image
[[https://vitaliklevin.github.io/files/images/im-a-teapot.png]]

#+BEGIN_SRC org
  [[https://vitaliklevin.github.io/files/svg/1f4be.svg]]
#+END_SRC

#+BEGIN_SRC org
  [[https://vitaliklevin.github.io/files/svg/1f4be.svg][Floppy Disk]]
#+END_SRC

** A code block
#+BEGIN_SRC python
  import logging
  logging.info("Just an info message")
#+END_SRC

#+NAME: codeblock1
#+BEGIN_SRC org
,#+BEGIN_EXAMPLE
Wait, what is the purpose of ~#+begin_example ... #+end_example~?
,#+END_EXAMPLE
#+END_SRC

#+NAME: codeblock2
#+BEGIN_SRC org
,#+CAPTION: GitHub won't render it
,#+NAME: can-be-ommited
,#+BEGIN_SRC html
  <p>Did you know that <code>RET</code> and <code>&lt;return&gt;</code> are aliases for <kbd>Ctrl</kbd>+<kbd>M</kbd>?</p>
,#+END_SRC
#+END_SRC