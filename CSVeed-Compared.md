_Disclaimer: this page is the personal opinion of Robert Bor_

I have taken a look at the following Java CSV libraries:
* **[Commons CSV](http://commons.apache.org/sandbox/csv/)**; Apache Commons project
* **[Flatpack](http://flatpack.sourceforge.net/)**; extensive tool, much more than just CSV
* **[JavaCSV](http://sourceforge.net/projects/javacsv/)**; two-class solution
* **[opencsv](http://opencsv.sourceforge.net/)**; very popular Csv-to-Bean transformer
* **[Super CSV](http://supercsv.sourceforge.net/)**; extensively details Csv-to-Bean transformer 
* **[jcsv](http://code.google.com/p/jcsv/)**; Csv parser experimenting with annotations

I checked out all the documentation and sites I could find on the tooling. After that I downloaded the latest know versions of the libraries and proceeded to run a couple of tests against them. The combination of these two activities gave me a pretty good feeling of the quality of the products. Enough to make a quality appraisal on each of them.

##[Commons CSV](http://commons.apache.org/sandbox/csv/)
Apache Commons CSV set out with a noble goal:

> There are three pre-existing BSD compatible CSV parsers which this component will hopefully make redundant

The project is still in the sandbox phase and has no releases in Maven Central yet. Given the time that has passed, it is doubtful it will ever grow to see its goal fulfilled. JARs have to be manually retrieved and added to the Maven dependencies.

Its primary focus is on the tokenizing process at which it excels. There is no support for Bean conversions. The documentation is extremely poor and mostly outdated, although the project is still being maintained.

##[Flatpack](http://flatpack.sourceforge.net/)
Flatpack is obviously a lot more than just CSV handling, which a glance at the website shows. Configuring the instructions is a convoluted and disassociated, using old-school XML configuration files. 

Flatpack can be a bit mean by failing silently. You will have to check the errors logs, because situations can become very nasty by its apparent willingness to gobble it all. 

Though the project has Maven Central entries, it is outdated (last update: 2008) and offers no support for Bean conversion.

##[JavaCSV](http://sourceforge.net/projects/javacsv/)

##[opencsv](http://opencsv.sourceforge.net/)

##[Super CSV](http://supercsv.sourceforge.net/)

##[jcsv](http://code.google.com/p/jcsv/)

#CSVeed
