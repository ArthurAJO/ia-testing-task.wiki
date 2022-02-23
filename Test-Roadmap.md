# Test Roadmap

## DuplicateFinder.Logic

### CollectEqualSize
1. TestCase
* Name: collectCandidatesInSizeMode_SHOULD_returnEmpty_WHEN_directoryIsEmpty
* Action: Try to collect duplicated items by size in an empty directory.
* Expected result: Assert an empty result.

2. TestCase
* Name: collectCandidatesInSizeMode_SHOULD_returnNotEmpty_WHEN_directoryHasDuplicatedItens
* Action: Try to collect duplicated items by size in not empty directory.
* Expected result: Assert not empty result.

3. TestCase
* Name: collectCandidatesInSizeMode_SHOULD_assertOne_WHEN_directoryHasOneDuplicatedBySize
* Action: Try to collect duplicated items by size in a directory with one duplicated by size file.
* Expected result: Assert one duplicated file by size.

4. TestCase
* Name: collectCandidatesInSizeMode_SHOULD_assertMoreThanOne_WHEN_directoryHasMoreThanOneDuplicatedBySize
* Action: Try to collect duplicated items by size in a directory with more than one duplicated file by size.
* Expected result: Assert more the amount oh the duplicated file by size provided for the test.

### CollectEqualNameAndSize

1. TestCase
* Name: collectCandidatesInSizeAndNameMode_SHOULD_returnEmpty_WHEN_directoryIsEmpty
* Action: Try to collect duplicated items by size and name in an empty directory.
* Expected result: Assert an empty result.

2. TestCase
* Name: collectCandidatesInSizeAndNameMode_SHOULD_returnNotEmpty_WHEN_directoryHasDuplicatedItens
* Action: Try to collect duplicated items by size and name in not empty directory.
* Expected result: Assert not empty result.

3. TestCase
* Name: collectCandidatesInSizeAndNameMode_SHOULD_assertOne_WHEN_directoryHasOneDuplicatedBySizeAndName
* Action: Try to collect duplicated items by size and name in a directory with one duplicated file by size and name.
* Expected result: Assert one duplicated file by size and name.

4. TestCase
* Name: collectCandidatesInSizeAndNameMode_SHOULD_assertMoreThanOne_WHEN_directoryHasMoreThanOneDuplicatedBySizeAndName
* Action: Try to collect duplicated items by size and name in a directory with more than one duplicated file by size and name.
* Expected result: Assert more the amount oh the duplicated file by size and name provided for the test.

### CheckCandidates
1. TestCase
* Name: checkCandidates_SHOULD_returnEmpty_WHEN_directoryIsEmpty
* Action: Try to collect duplicated items by hash in an empty directory.
* Expected result: Assert an empty result.

2. TestCase
* Name: checkCandidates_SHOULD_returnNotEmpty_WHEN_directoryHasDuplicatedItens
* Action: Try to collect duplicated items by hash in not empty directory.
* Expected result: Assert not empty result.

3. TestCase
* Name: checkCandidates_SHOULD_assertOne_WHEN_directoryHasOneDuplicatedByHash
* Action: Try to collect duplicated items by hash in a directory with one duplicated file by hash.
* Expected result: Assert one duplicated file by hash.

4. TestCase
* Name: checkCandidates_SHOULD_assertMoreThanOne_WHEN_directoryHasMoreThanOneDuplicatedBySizeAndName
* Action: Try to collect duplicated items by hash in a directory with more than one duplicated file by hash.
* Expected result: Assert more the amount oh the duplicated file by hash provided for the test.


***

### Note: 
The _CollectEqualNameAndSize_ and _CheckCandidates_ modes were created in a special observation of duplicated by size and name in a directory. As the tests were made by creating a temporary structure of data, in a TempDirectory on PC, it was not possible to verify the condition of duplication by name in the same directory because Windows does not allow the creation of two different files with the same name. 

It would be necessary to check this condition of operation with the Isar team (in a real situation of refactoring and testing by TDD). Although, at a first glance, the code is responding correctly to the expectations, as mentioned on the Word guide sent to the selective process' participants. Then, to test the condition of duplicates by size and name, a small refactoring was made to catch duplicated files in different child directories with the same file, what could validate the code properly. The refactoring was pointed in one specific commit to be easily found, understood and approved or denied.

This is a common step that appears during the test coverage growth on TDD process, that could be the opportunity to change the codebase and make it more aligned with the real use of the software on the Operational System of Isar Aeroespace.


***

## DuplicateFinder: [New Feature] Rename Duplicated Items

1. TestCase
* Name: RenameDuplicatedFiles_SHOULD_returnDuplicateType_WHEN_deliverAReturn
* Action: Verify if the RenameDuplicatedFiles' type of return is congruent with the application.
* Expected result: Assert if the result is assignable from the type.

2. TestCase
* Name: RenameDuplicatedFiles_SHOULD_returnEmpty_WHEN_duplicatedItemsAreEmpty
* Action: RenameDuplicatedFiles tries to rename the duplicated items in a directory with no duplicated files.
* Expected result: Assert empty result.

3. TestCase
* Name: RenameDuplicatedFiles_SHOULD_renameAllTheInputFiles_WHEN_duplicatedItemsAreNotEmpty
* Action: RenameDuplicatedFiles tries to rename the duplicated items in a directory with duplicated files.
* Expected result: Assert the number of duplicated file equal the number of renamed files.

4. TestCase
* Name: RenameDuplicatedFiles_SHOULD_renameFiles_WHEN_renamedFileNameAlreadyExist
* Action: RenameDuplicatedFiles tries to rename the duplicated items in a directory in which the name tried to set already exist.
* Expected result: Assert renamed names, without overwrite already existed files, as expected.

5. TestCase
* Name: RenameDuplicatedFilesWithBlacklistCheck_SHOULD_notRenameFiles_WHEN_pathIsBlacklisted
* Action: RenameDuplicatedFilesWithBlacklistCheck tries to rename the duplicated items in a blacklisted path.
* Expected result: Assert empty result.

6. TestCase
* Name: RenameDuplicatedFilesWithBlacklistCheck_SHOULD_renameFiles_WHEN_pathIsNotBlacklisted
* Action: RenameDuplicatedFilesWithBlacklistCheck tries to rename the duplicated items in a not blacklisted path.
* Expected result: Assert not empty result.

7. TestCase
* Name: RenameDuplicatedFilesWithBlacklistCheck_SHOULD_renameAllTheInputFiles_WHEN_deliverAReturn
* Action: RenameDuplicatedFilesWithBlacklistCheck tries to rename the duplicated items in a directory with duplicated files.
* Expected result: Assert the number of duplicated file equal the number of renamed files.

8. TestCase
* Name: RenameDuplicatedFilesWithBlacklistCheck_SHOULD_renameFiles_WHEN_renamedFileNameAlreadyExist
* Action: RenameDuplicatedFilesWithBlacklistCheck tries to rename the duplicated items in a directory in which the name tried to set already exist.
* Expected result: Assert renamed names, without overwrite already existed files, as expected.

*** 
### Note: 
The Integration test in the application returned an exception: "System.UnauthorizedAccessException: 'Access to the path is denied.'".
A possible resolution would be added in the manifest of the app, the administrator authorization.
Although this error appears during the integration test, the unit tests are working properly, what should be discussed to understand the best decision to solve the issue.