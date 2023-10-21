Welcome to the DfRefactor wiki!

DFRefactor - The Automated Refactoring Tool for DataFlex

DFRefactor is a tool written in DataFlex that helps with refactoring of old legacy DataFlex code. It consists of a series of functions to help in the refactoring process. Each refactoring function that can be used to refactor code must be entered into the main function repository, the RefactorFuncLib.pkg class.
All new refactoring functions must also be registered with the FuntionMaintenance view (Functions data table).

There are several types of refactoring functions, but in general, the source is passed to functions one source line at a time. Each function must have an interface of a "String ByRef sSourceLine" and a second optional "String sParameter". All functions must return a Boolean True if the passed source line was changed.

It consists of three important programs;
- TestBench.src - A test bench used when developing & testing new refactoring functions.
- DFUnit_Testrunner.src - A series of unit tests. You must add several unit tests for each refactoring function that is to be added to the function repository.
- DFRefactor.src - The main refactoring program that is used after all refactoring functions have been proven to work as intended.

You need a DataFlex Studio 19.1 or later to compile the source file DFRefactor.src to an executable.