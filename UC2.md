UC2| CreateRep
-- | --
Actors | College Rep
Description | College Rep creates a new user account using this functionality.
Precondition | College rep does not already have an account associated with email.
Trigger Action | College rep clicks on “Create Account” button to enter the use case
Steps | <ul><li>College Rep fills in the new user information in the displayed form. </li><li>Following new user information is required-   </li><ul><li>University Name, email address</li></ul><li>Following new user information is optional - </li><ul><li>Street Address, City, Zip Code, Country, phone number</li></ul><li>User clicks “Create” button at the end of filling the form to create a new account. </li><li>Email is sent to Site Administrator to approve account. </li><li>College Rep opens email from Site Admin with link to set password. </li><li>College Rep fills in the reset password information in the displayed form. </li><ul><li>New password</li><li>New password confirmation</li></ul></ul>
Exceptions | <ul><li>College Rep enters incorrect information</li><ul><li>Email address entered does not conform to email standard. </li><li>Email address specified is already in use.</li></ul></ul>
Exit Condition | A message of success is displayed on screen