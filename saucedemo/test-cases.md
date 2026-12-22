# Test case matrix

Use the credentials displayed by [SauceDemo](https://www.saucedemo.com/). Start each check on the login page with no active signed-in session. The keyboard checks are the two paths of practice case **TC-LOGIN-002**; the other cases are proposed and have not been run for this sample.

| ID | Scenario | Steps | Expected | Status |
| --- | --- | --- | --- | --- |
| TC-LOGIN-002A | Enter from Username | Fill in both fields with valid demo credentials. Return focus to Username and press Enter. | The Products page opens. | Pass |
| TC-LOGIN-002B | Enter from Password | Fill in both fields with valid demo credentials. Put focus in Password and press Enter. | The Products page opens. | Pass |
| TC-LOGIN-003 | Submit with the Login button | Fill in both fields with valid demo credentials. Select Login. | The Products page opens. | Not run |
| TC-LOGIN-004 | Password left blank | Enter a valid demo username, leave Password blank, and select Login. | The login form remains visible and explains that a password is required. | Not run |
| TC-LOGIN-005 | Keyboard navigation | From the login page, use Tab to navigate through Username, Password, and Login. | Each control is reachable in a logical order and has a visible focus indicator. | Not run |

For new runs, record the test date, browser and version, actual result, and evidence where helpful. Use only public demo data.
