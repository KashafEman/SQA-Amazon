Test Plan Document

Project Name: Amazon Login Functionality Testing

Prepared By: Kashaf Eman  
Role: QA Engineer (Manual Testing)



1. Objective

The objective of this testing is to verify that the login functionality works correctly, allowing users to securely access their accounts using valid credentials and handling invalid inputs appropriately.



2. Scope

In Scope:
1. Login using valid email and password
2. Validation of invalid credentials
3. Input field validations (empty fields, invalid formats)
4. Error message verification

Out of Scope:
1. Payment processing
2. Order management
3. User registration (Sign Up)
4. Backend authentication logic
5. Performance and load testing



3. Testing Types

1. Functional Testing
2. UI Testing
3. Negative Testing
4. Exploratory Testing



4. Test Environment

1. Application: Amazon Website
2. Browser: Google Chrome
3. Operating System: Windows 11
4. Internet Connection: Stable broadband



5. Test Data

1. Valid credentials (e.g., user@test.com / Valid@123)
2. Invalid password (e.g., wrong123)
3. Unregistered email (e.g., unknown@test.com)
4. Empty fields
5. Invalid email formats (e.g., usertest.com)
6. Special characters (e.g., '@#$%')



6. Entry Criteria

1. Website is accessible
2. Login page is available
3. Test data is prepared
4. Internet connection is stable



7. Exit Criteria

1. All planned test cases executed
2. Results documented
3. No critical defects found within scope



8. Deliverables

1. Test Plan Document
2. Test Scenarios
3. Test Cases
4. Bug Report
5. Test Summary Report



9. Risks and Limitations

1. No access to backend authentication system
2. Limited to UI-level validation only
3. Security testing (e.g., brute force attacks) not performed
4. Behavior may vary based on region or account type



10. Conclusion

This test plan defines the strategy for validating the login functionality. Testing ensures that users can log in successfully under valid conditions and that the system handles invalid inputs gracefully within the defined scope.