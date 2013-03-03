The basic architecture consists of four layers, which correspond with the package structure:
* **api**; Facade for bean and row, used to have a single class for interacting the underlying layers
* **bean**; layer responsible for translating rows to Beans.
* **row**; layer responsible for translating tokens to lines and lines to headers and rows.
* **token**; layer responsible for parsing the CSV file one symbol at a time and translating those to tokens and lines. 

Furthermore, there are two auxiliary packages:
* **[annotations](https://github.com/robert-bor/CSVeed/wiki/Annotations)**; various annotations for instructing the bean, row and token classes.
* **report**; structure for reporting back errors with references to the original CSV row

##api
Design goal: _a single Facade for interacting with the underlying layers, intuitive in usage and operation_

##bean
Design goal: _user-friendly (ie, low-maintenance for user) way of converting CSV rows into Beans_

##row
Design goal: _collecting headers and rows, while maintaining links to the original line text for later reference_

##token
Design goal: _most versatile and effective way of tokenizing CSV files, without forward reading, one symbol at a time_

##report
Design goal: _ability to trace back errors on a property to the original cell in the CSV line, even after the conversion process has taken place_

##annotations
Design goal: _an intuitive way of defining parsing and mapping instructions directly associated with the Bean class and properties_

#Design choices
