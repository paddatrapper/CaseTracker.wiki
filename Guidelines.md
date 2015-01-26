CaseTracker follows [Google Java Style](https://google-styleguide.googlecode.com/svn/trunk/javaguide.html). The only exceptions are:
 * Spaces and not tabs.
 * Indents are 4 spaces wide.

If there are any issues with the coding style open an issue for it or chat to us in the IRC (#reddit-progether) on freenode.

Test Driven Development
=======================
Test Driven Development (TDD) is a development philosophy that ensures stable code base by testing any and all assumptions made by the developers. It also ensures that changes to one part of the code base does not break another part unexpectedly.

Practically this means writing unit tests. Then writing the code that makes them pass. TDD makes refractoring easy once the initial code is written as the tests will bring attention to any failures that are the result of the refactor.