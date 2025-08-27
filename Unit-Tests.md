## Unit Testing Guidelines
This document explains how we structure and write unit tests for Bewitched using the Unity Test Framework (UTF). Please follow these conventions so our tests remain clean, consistent, and easy to maintain.

## Test Location
- All test scripts are located in: Scripts > Tests
- Keeping tests in one folder ensures organization and makes them easy to find.

## Naming Conventions
#### Test Script Naming
- Each test script should match the name of the class it is testing, with 'Tests' appended.
  - Example:
    - Script: PlayerController.cs
    - Tests: PlayerControllerTests.cs
  - This helps us quickly see which script the tests belong to.
#### Test Function Naming
- Each test method should follow this pattern: FunctionName_ExpectedBehavior
  - Example:
    - AddHealth_CapsAtMax → Tests that AddHealth caps health at the maximum value.
  - This format makes it immediately clear what function is being tested and what the expected outcome is.

## Writing Tests
Follow the AAA pattern:

1. Arrange → Set up the state, objects, and inputs for the test.
2. Act → Call the function you want to test.
3. Assert → Verify the output or side effects are correct.

## References
Here are some quick video tutorials we recommend before writing your first test:
- [Intro to Unity Testing]( https://www.youtube.com/watch?v=tAfm_-yJSsM)
- [Testing MonoBehaviours]( https://www.youtube.com/watch?v=5EqT_sMaWsE)

