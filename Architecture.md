The basic architecture consists of four layers, which correspond with the package structure:
* **api**; Facade for bean and row, used to have a single class for interacting the underlying layers
* **bean**; layer responsible for translating rows to Beans.
* **row**; layer responsible for translating tokens to lines and lines to headers and rows.
* **token**; layer responsible for parsing the CSV file one symbol at a time and translating those to tokens and lines. 

