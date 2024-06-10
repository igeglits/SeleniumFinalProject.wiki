- **utils**


The utils directory contains utility classes that support various common tasks and functionalities used throughout the testing framework. These utilities help in asserting test conditions, managing WebDriver instances, handling HTTP status codes, waiting for elements, collecting web elements, and generating random strings.

**AssertionUtils**

> Provides utility methods for assertions used in tests.

**CheckHttpStatus**

> Provides a method to check the HTTP status code of a given URL.

**DriverProvider**

> Manages the WebDriver instance used in tests.

**ExplicitWaitsReturnWebElm**

> Provides methods for explicit waits for various WebElement states.

**ProductSectionProductsWebElementsCollectorToList**

> Collects URLs of product elements from a section with pagination support.

**StringRandomizer**

> Generates a random string of a specified length.


- **pages**

The pages directory contains page object classes that represent various web pages within the application being tested. These classes encapsulate the elements and functionalities of each page, providing methods to interact with them.

**AyurvedicTeasPage**

> Represents the Ayurvedic Teas page, with methods to open the page and locators for elements.

**BasePage**

> Provides common functionalities for all pages, including login and navigation.

**EditProfilePage**

> Represents the Edit Profile page, providing methods to interact with profile fields.

**MyCartPage**

> Represents the My Cart page, allowing interactions with the cart and order placement.

**RegistrationPage**

> Represents the Registration page, with methods to fill in and submit the registration form.


- **tests**

**AyurvedicTeasPageTest:** 
> This class tests whether all product links in the Ayurvedic Teas page, including those on multiple pages (pagination), return a status code of 200.

**BasePageLoginTest:** 
> It verifies different scenarios of login functionality, including successful login, wrong password, wrong username, and combinations of wrong username and password.

**BasePageVisibleElementsWithUrlTest:** 
> This class checks whether all visible elements with URLs on the page return a status code of 200.

**EditProfilePageTest:** 
> Tests the functionality of the profile edit page, including changing the name and address fields, validation of field values, and handling various edge cases.

**MyCartPageTest:** 
> Tests functionalities related to the cart, such as verifying the correct price of products in the cart and checking for error messages when placing an order without choosing a delivery method.

**RegistrationPageTest:** 
> This class tests the registration page functionality, including scenarios such as registering with already registered email and username and registering with all fields empty.