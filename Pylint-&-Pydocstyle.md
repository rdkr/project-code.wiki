## Pylint & Pydocstyle

Lint, or a linter, is a tool that analyzes source code to flag programming errors, bugs, stylistic errors, and suspicious constructs. 

[Pylint](https://pylint.readthedocs.io/en/latest/) is a linting tool for the Python programming language. It follows the style recommended by [PEP8](https://www.python.org/dev/peps/pep-0008/), the Python style guide. [Pydocstyle](http://www.pydocstyle.org/en/stable/#) is a static analysis tool for checking compliance with Python docstring conventions.

Pylint and Pydocstyle will display a messages after analyzes the code, the messages are classified under various categories such as errors and warnings. Pylint gives the code an overall mark, based on the number and severity of the warnings and errors. However Pylint and Pydocstyle should not be taken as gospel and they may warn you about things that you have conscientiously done. 

The big advantage with Pylint is that it is highly configurable. Within this project we have modified the pylintrc file to customize which errors or conventions are important to us. In particular we have set Pylint to ignore upper case PEP8 constant rule, as per rdkr's preference.