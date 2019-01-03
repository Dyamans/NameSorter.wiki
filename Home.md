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
 NUnit, NUnit3TestAdapter

**Requirement**
Build a name sorter. Given a set of names, order that set first by last name, then by any given names the person may have. A name must have at least 1 given name and may have up to 3 given names.

**Example Usage**
Given a file called unsorted-names-list.txt containing the following list of names;
* 1. Janet Parsons
* 1. Vaughn Lewis
* 1. Adonis Julius Archer
* 1. Shelby Nathan Yoder
* 1. Marin Alvarez
* 1. London Lindsey
* 1. Beau Tristan Bentley
* 1. Leo Gardner
* 1. Hunter Uriah Mathew Clarke
* 1. Mikayla Lopez
* 1. Frankie Conner Ritter

Executing the program in the following way;
name-sorter ./unsorted-names-list.txt
Should result the sorted names to screen;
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


