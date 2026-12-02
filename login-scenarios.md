# Login Scenarios

## Successful login
Given I have a registered account and I am on the login page
When I enter the correct email and password and select Log in
Then my dashboard opens and my account name is shown

## Failed login
Given I have a registered account and I am on the login page
When I enter the correct email with an incorrect password and select Log in
Then I stay on the login page and see Invalid email or password
And I cannot access the dashboard
