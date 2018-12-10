## Welcome to the cportlib wiki!

### Overview
This library manages parallel task processing in concurrent environment. It provides mechanism for asynchronous execution of multiple task handlers and invocation of callback handlers after task completion. It is written in C++ using many of the features provided by the C++11 ISO standard and because of that it does not aim to support compilers that do not conform to it.

### Main library goals
* Must provide an easy to use interface for asynchronous task execution.
* Must on first place work correctly. Performance comes after that.
* Should be portable to the most popular compilers such as g++ (GCC), clang and VC++.
* Should not use any other libraries except the C++ Standard Library.

### Tested compilers
Linux:
* GCC, C++11: 4.8.2
* Clang 3.5

Windows:
* Visual C++ 12.0 (including Update 2)
* GCC (MinGW 4.8.2)

Go to [Quick-Tutorial](https://github.com/orlinhristov/cportlib/wiki/Quick-Tutorial)
