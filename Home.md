# DuplicateFinder - a test to the Selective Process of Isar Aerospace

DuplicateFinder is a Windows Presentation Foundation software capable to verify the presence of duplicated archives in a given directory, by the provision of its path inside the computer. It is a legacy software that needs to be checked and tested to insert new features and assert its quality and test cases coverage.

## Functionalities 

The software consists of an interface with a field to provide the path of the directory to be analyzed and assert about the contained files. 
After fill the path, it is necessary to press the button "Launch" to run the application and receive information about the files' analysis, which are:
* Verify if there are files duplicated by size;
* Verify if there are files duplicated by size and name;
* Verify if there are files duplicated by MD5.

## Architecture

### DuplicateFinder.Console

### DuplicateFinder.Logic

### DuplicateFinderWPF

### DuplicateFinder.Tests

## New features

To improve the software activities, it is required to implement a new feature: **rename any duplicate file found**.
This task should follow some specific requirements:
* Just the file names should be changed, not their current directory;
* Assert to not overwrite any other files in the directory that may already have the new name that we’re trying to set;
* Some files are going to be blacklisted, files required to not change their names anyway (their name are in the file “files blacklist.txt”).

## Test Assertiveness

### Test Roadmap

1)	Analyze the software to be extended. Based on your findings provide some documentation with relevant details about its current tech stack, functionalities, architecture, and other aspects important to a correct TDD approach.

