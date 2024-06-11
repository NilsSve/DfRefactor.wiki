Welcome to the DfRefactor wiki!

DFRefactor - The Automated Refactoring Tool for DataFlex

DFRefactor is a tool written in DataFlex that helps with the refactoring of old legacy DataFlex code. It consists of a series of functions to help in the refactoring process. Each refactoring function to be used when refactoring must be entered into the main function repository, the RefactorFuncLib.pkg class.
All new refactoring functions must also be registered with the FuntionMaintenance view (Functions data table).

There are several types of refactoring functions, but in general, source code is passed to functions one source line at a time. Each function must have an interface of a "String ByRef sSourceLine" and a second optional "String sParameter". All functions must return a Boolean True if the passed source line was changed.

It consists of three important programs;
- TestBench.src - A test bench used when developing & testing new refactoring functions.
- DFUnit_Testrunner.src - A series of unit tests. You must add several unit tests for each refactoring function that is to be added to the function repository.
- DFRefactor.src - The main refactoring program to be used after all refactoring functions have been proven to work as intended.

You need a DataFlex Studio 23.0 or later to compile the source file DFRefactor.src to an executable. (Earlier version of this project is available for earlier DataFlex versions)