# DuplicateFinder - a test to the Selective Process of Isar Aerospace

DuplicateFinder is a Windows Presentation Foundation software capable to verify the presence of duplicated archives in a given directory, by the provision of its path inside the computer. It is a legacy software that needs to be checked and tested to insert new features and assert its quality and test cases coverage.

## Functionalities 

The software consists of an interface with a field to provide the path of the directory to be analyzed and assert about the contained files. 
After fill the path, it is necessary to press the button "Launch" to run the application and receive information about the files' analysis, which are:
* Verify if there are files duplicated by size;
* Verify if there are files duplicated by size and name;
* Verify if there are files duplicated by MD5.

## Architecture

The architecture is divided in the projects levels named Console, Logic, WPF and Test. The last one was created to the test creation step, in order to attend better the coverage of the legacy codebase and to follow the TDD principles to the new features development.

### DuplicateFinder.Console

Includes the methods and classes related to the console view of the application.

### DuplicateFinder.Logic

Includes the logic methods of the application, interfaces and classes to follow the rules of behavior of the app.

### DuplicateFinderWPF

Integrates and includes the logic and console methods, in order to launch the application properly.

### [New] DuplicateFinder.Test

Directory in which all the tests, the ones to test the legacy logic and the new ones to test the new feature of rename duplicated files, are implemented, following the test roadmap and the note considerations included in the page [Test Roadmap](https://github.com/ArthurAJO/ia-testing-task/wiki/Test-Roadmap).

## New features

To improve the software activities, it is required to implement a new feature: **rename any duplicate file found**.
This task should follow some specific requirements:
* Just the file names should be changed, not their current directory;
* Assert to not overwrite any other files in the directory that may already have the new name that we’re trying to set;
* Some files are going to be blacklisted, files required to not change their names anyway (their name are in the file “files blacklist.txt”).

## Test Assertiveness

To implement the tests properly based on TDD principles, it would be necessary to map all the functions/methods created in the codebase to manipulate and manage the classes in the application. These tests, in the case of DuplicateFinder could be related to the logic based on Unit Tests, to the UI (user Interface) based on UI Tests and to the integration of all the different classes implemented, based on the Integration Tests.

However, in order to test and implement the new feature in the context of this selection process, the Unit Tests could be the main focus, being then chosen for the purpose. To facilitate the process, the [Test Roadmap](https://github.com/ArthurAJO/ia-testing-task/wiki/Test-Roadmap) was creates as another GitHub Wiki page.

1)	Analyze the software to be extended. Based on your findings provide some documentation with relevant details about its current tech stack, functionalities, architecture, and other aspects important to a correct TDD approach.

