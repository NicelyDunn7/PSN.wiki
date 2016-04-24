## 1.) User Acceptance Testing Scenarios:
* Allow users to create a profile, add details, and connect with others in a “beta” testing scenario
    * Once user creates a profile, they should be able to log in with their credentials, and if successful, be sent to their profiles home page.
    * Is the user allowed to edit and update their profile?
    * The “news feed” should be unique, and properly functioning (Be able to like, comment, etc...).  Does the news feed refresh after a “post” is made?
* Ask the user to navigate the interface, and observe how simple and efficient it is
    * Is the login page an annoyance?
    * If login information is entered incorrectly, does it alert the user concisely?

## 2.)  Unit Test Scenarios:
* Test for data restrictions in certain scenarios
    * Ex. Email must be formatted correctly or else an error is thrown
* Enter in data to the database and then call it to check if the data is stored properly
* We will test that each module is executing its task properly.
* If an error occurs in the compilation of the code, trace it back to its source module
    * If there are multiple modules with errors, correct them one by one until the problem as a whole has been fixed

## 3.)  Regression Testing:
* Regression testing is testing that verifies that software that was previously developed still works properly after it was changed or interfaced with other software.
* Plan: 
    * If software that we are currently using is updated or modified, make sure that our programs and functions are still working properly.
    * If a function is changed or updated, make sure that it did not affect relations with other functions
I.e.)  
          * If the registration page is updated, make sure it still stores correctly in the database, and also be able to still log in after registering.

## 4.) Integration Testing:
* Integration Testing is the process of combining and testing program units in multiple ways
* Our team will perform integration testing by continuously checking the flow of the website as we add and update to it.
    * Ex. Once the news feed is accomplished, test to be able to smoothly navigate from the news feed page to a profile or vice versa.
    * Ex. Registering multiple users and businesses, and then attempt to have them interact with one another
* What needs to be integrated?
    * The registration and the login pages
    * The different interactions when logging in as a user vs a business
    * User and business interaction
    * The homepage, profile, news feed
* When?
    * When everything is functioning in terms of an operational standpoint
    * After the there is full functionality in terms of database to website integration

## 5.)  Tests for verification and validation:
* The process of checking that a software system meets specifications and that it fulfills its intended purpose.
    * Verification: Are we building the product right?
        * User testing
        * Regression testing
        * Integration testing
    * Validation:  Are we building the right product?
        * User acceptance test

## 6.) Edge Cases
* Edge cases are cases that test the extremes of the software.
    * Example 1:
        * Entering in only a single letter for each field when registering, and check to see if the system accepts it (Hint: It should not).
    * Example 2:
        * Enter an age that is not possible e.g. 1000.
    * Example 3:
        * Attempting to sign in with a blank password or a blank username, not both.
    * Example 4: 
        * Entering in a job start date that is invalid or impossible.

## 7.) Testing Results
* Comments from Testers:
    * When searching for a name, the search bar goes blank after hitting enter. I no longer can read what name I'm on.
    * Data Visualization was displaying no data (due to registering as a student), but percentages still appeared and looked clustered.
    * Had trouble with the buttons. Accidentally logged themselves out when not knowing which button was which.
    * Should say where you work not just what you do at your work

Other Wikis: 
* [Home](https://github.com/dpdunn10/MizSENG/wiki)
* [Sprint 1](https://github.com/dpdunn10/PSN/wiki/Sprint-1)
* [Sprint 2](https://github.com/dpdunn10/PSN/wiki/Sprint-2)
* [Sprint 3](https://github.com/dpdunn10/PSN/wiki/Sprint-3)
* [Sprint 4](https://github.com/dpdunn10/PSN/wiki/Sprint-4)
             
