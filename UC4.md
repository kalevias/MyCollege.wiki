UC4| RecoverPassword
-- | --
Actors | Student, College Rep, Site Administrator
Description | User recovers forgotten password using this functionality.
Precondition | User has a preexisting account with MyCollege.
Trigger Action | User clicks on “Forgot my Password”  to enter use case.
Steps | <ul><li>User fills in the recover password information in the displayed form.</li><li> The Following information is required to recover password </li><ul><li>Email Address</li></ul><li>User clicks “Send Email to Reset Password” button after filling in the displayed form. </li><li>User opens Email sent from MyCollege containing the link to reset password. </li><li>User fills in the password reset information in the displayed form. </li><ul><li>New password</li><li>New password confirmation</li></ul></ul>
Exceptions | <ul><li>User enters incorrect information</li><ul><li>Email address entered does not conform to email standard. </li><li>Email address entered does not match an associated MyCollege account.</li></ul></ul>
Exit Condition | A confirmation message is displayed on screen confirming the creation of the new account.