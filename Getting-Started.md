Developers with any level of skill in Java are always welcome. CaseTracker makes use of [Maven](maven.apache.org) to manage the life cycle of the project. 

CaseTracker follows [Test Driven Development](http://en.wikipedia.org/wiki/Test-driven_development) and [Clean Code](https://www.ufm.edu/images/0/04/Clean_Code.pdf) principles. This means that all pull requests should include Unit Tests for the code that it deals with.

The [[Business Logic]] page outlines the specifics of what is required from CaseTracker and the planned implementation. Please note that this is only **planned** and so we are open to alternative suggestions. Case Tracker makes use of a [[Database]] currently hosted on kritsit.ddns.net on port 3306.

Set Up
=======

 1. Install Maven and at least JDK 7.
 1. Fork and clone the CaseTracker repository.

Development
============
 1. Create an issue for the feature you are implementing or bug you are fixing. This prevents overlapping of work and other painful things.
 1. Checkout a feature branch to work in.
 1. Write unit tests for the intended feature or bug fix.
 1. Write the code that makes the unit tests pass.
 1. Refractor code.
 1. Repeat 3 - 5 until the feature is complete or bug is fixed.
 1. Commit your changes to your branch.
 1. Create a Pull Request to the master repository.

CaseTracker is two discrete applications - the client and the server. These can be run using the scripts [test_client.sh](https://github.com/paddatrapper/CaseTracker/blob/master/scripts/test_client.sh) and [test_server.sh](https://github.com/paddatrapper/CaseTracker/blob/master/scripts/test_server.sh) if development is done on Linux. Otherwise `mvn test` from within the [client](https://github.com/paddatrapper/CaseTracker/tree/master/client) or [server](https://github.com/paddatrapper/CaseTracker/tree/master/server) directories will run the tests. 

**Please Note:** The server needs to be running when the client is tested:

`java -jar server/target/server-0.1a-SNAPSHOT-jar-with-dependencies.jar`