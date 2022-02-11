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

## Test Assertiveness

# New features

To improve the software activities, it is required to implement a new feature: **rename any duplicate file found**.
This task should follow some specific requirements:
* Just the file names should be changed, not their current directory;
* Assert to not overwrite any other files in the directory that may already have the new name that we’re trying to set;
* Some files are going to be blacklisted, files required to not change their names anyway (their name are in the file “files blacklist.txt”).

### Test Roadmap

Hey! How are you doing, mate?
So, the feature we need now is very simple. We want to use the DuplicateFinder software to rename any duplicate file found by selecting it from the results and entering the new filename. We want the files to stay in place, it means that just their names should change, not the directory! We also want to make sure not to overwrite any other files that may already have the name that we’re trying to set (there are very important files in the folders we’re using this software that don’t have a backup!). 
Also, some files are going to be blacklisted (because we don’t want to change their names anyway). The blacklisted file paths will be contained in a txt resource embedded in the application (it’s called “files blacklist.txt”), so the software will read them from there when the feature is implemented. 
Please, ensure no old feature crashes during the implementation of the new feature… it’s working pretty well for us right now.


1)	Analyze the software to be extended. Based on your findings provide some documentation with relevant details about its current tech stack, functionalities, architecture, and other aspects important to a correct TDD approach.

