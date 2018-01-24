UC1| CreateStudent
-- | --
Actors | Student
Description | Student creates a new user account using this functionality.
Precondition | Student does not already have an account associated with email.
Trigger Action | Student clicks on “Create Account” button to enter the use case
Steps | <ol><li>User fills in the new user information in the displayed form. </li><li>Following new user information is required- </li> <ol><li>First Name, Last Name, password,  confirm password, Email address</li></ol><li>Following new user information is optional - </li><ol><li>Street Address, City, Postal Code, State/Province, Country, phone number</li></ol><li>User clicks “Create” button at the end of filling the form to create a new account. </li><li>Message of success is displayed on the screen. </li><li>System sends user an email containing a link to confirm account. </li><li>User opens email sent from MyCollege and clicks the link to confirm the account.</li></ol>
Exceptions | <ul><li>User enters incorrect information</li><ul><li>Email address doesn’t conform to email standard. </li><li>Postal code, State, Phone numbers etc. do not conform to standard. </li><li>Email address specified is already in use.</li></ul></ul>
Exit Condition | A message of success is displayed on screen