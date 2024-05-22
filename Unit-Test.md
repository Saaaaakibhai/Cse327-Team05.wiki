# Junit - Unit Testing Framework
## Overview
JUnit is a testing framework for Java applications. It provides annotations to identify methods that specify a test, setup, and teardown methods to prepare and clean up test environments, and various assertion methods to check expected results.
## Test Fixture:
A test fixture is a fixed state of a set of objects used as a baseline for running tests. It includes the setup needed before running tests and cleanup after tests. Test fixtures ensure that there is a well-known and fixed environment in which tests are run so that results are repeatable.
## Test Case:
A test case is a single unit of testing. It is a method within a test class that contains the code to test a specific aspect of the code being tested. Each test case checks for a specific condition and uses assertions to validate the expected result.
## Test Suite:
A test suite is a collection of test cases that can be executed together. It is used to bundle a few unit test cases and run them together.
## Test Runner:
A test runner is a component that orchestrates the execution of tests and provides the result. In JUnit, test runners can be executed in various ways, 
such as through an IDE, build tools like Maven or Gradle, or command line.

Example: 
    @Test
    void login() {
        LoginController loginController = new LoginController(True);
        String result = loginController.login(True);
        Assertions.assertEquals("True",result);
    }

## Usage:
* Place cursor in class file name then click in Clt+Shift+T then open Junit test.java file 
* Add This Dependency in your pom.xml file
		<dependency>
			<groupId>org.junit.jupiter</groupId>
			<artifactId>junit-jupiter</artifactId>
			<version>RELEASE</version>
			<scope>test</scope>
		</dependency>
* Functions that are to be tested should include test assertions.
* Common Annotations: 
1. @Test: Marks a method as a test method.
2. @BeforeEach: Runs before each test.
3. @AfterEach: Runs after each test.
4. @BeforeAll: Runs once before all tests.
5. @AfterAll: Runs once after all tests.
6. @Disabled: Disables a test method or class.
[Junit Procedure in Intellij](https://www.youtube.com/watch?v=Zi67qUHbq-c)