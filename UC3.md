UC3 | CreateAdministrator
-- | --
Actors | Site Administrator
Description | Existing site administrator creates a new site administrator account using this functionality.
Precondition | New site administrator does not already have an account associated with email.
Trigger Action | Existing site administrator clicks on “Create Account” button to enter the use case
Steps | <ul><li>Site administrator fills in the new user information in the displayed form. </li><li>Following new user information is required-   </li><ul><li>First Name, Last Name, password,  confirm password, Email address</li></ul><li>Following new user information is optional - </li><ul><li>Street Address, City, Zip Code, Country, phone number</li></ul><li>Site administrator clicks “Create” button at the end of filling the form to create a new account. </li><li>Email is sent to site administrator to approve account. </li><li>Existing site administrator approves the new site administrator account</li><li>New site administrator is sent a password reset email via the email address specified by the existing site administrator during account creation</li><li>New site administrator fills in the reset password information in the displayed form. </li><ul><li>New password</li><li>New password confirmation</li></ul></ul>
Exceptions | <ul><li>Site administrator enters incorrect information</li><ul><li>Email address entered does not conform to email standard.</li></ul></ul>
Exit Condition | A message of success is displayed on screen