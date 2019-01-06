Welcome to the NameSorter wiki!

**About**
The NameSorter is a c sharp program. It's a sorting program.
 
**Project organization**
* /NameSorter - core NameSorter project
* /NameSorterTests - NUnit unit tests
* /NameSorter.sln - root VisualStudio solution

**Interface**
* ISorter 

**Classes**
* Person.cs
* NameSorter.cs
* Utilities.cs

**Unit testing**
* NameSorterTest.cs

**Tools for Development**
 Visual Studio 2017
 NUnit2.6.4, NUnit3TestAdapter

**Build, Deploy and Test**
Travis CI is used to build, deploy and running unit tests. You can refer the yml file.

**Requirement**
Build a name sorter. Given a set of names, order that set first by last name, then by any given names the person may have. A name must have at least 1 given name and may have up to 3 given names.

**Example Usage**
Given a file called unsorted-names-list.txt containing the following list of names;
* Janet Parsons
* Vaughn Lewis
* Adonis Julius Archer
* Shelby Nathan Yoder
* Marin Alvarez
* London Lindsey
* Beau Tristan Bentley
* Leo Gardner
* Hunter Uriah Mathew Clarke
* Mikayla Lopez
* Frankie Conner Ritter

Executing the program in the following way;
name-sorter ./unsorted-names-list.txt
Should result in the sorted names to screen;
* Marin Alvarez
* Adonis Julius Archer
* Beau Tristan Bentley
* Hunter Uriah Mathew Clarke
* Leo Gardner
* Vaughn Lewis
* London Lindsey
* Mikayla Lopez
* Janet Parsons
* Frankie Conner Ritter
* Shelby Nathan Yoder

and a file in the working directory called sorted-names-list.txt containing the sorted names.

**Solution**
Refer the class NameSorter and test class NameSorterTests will understand the implementation.

**Txt files**
Two files used unsorted-names-list.txt for reading and sorted-names-list.txt file for writing. Build path used for the reading and writing.
