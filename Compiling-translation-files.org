To rebuild the translation files, run the following commands:

#+BEGIN_EXAMPLE
grunt pot
msgmerge -o lang/es_ES.po.merged lang/es_ES.po lang/largo.pot
mv lang/es_ES.po.merged lang/es_ES.po
grunt po2mo
#+END_EXAMPLE
