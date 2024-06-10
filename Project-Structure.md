- **utils**

Description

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

Description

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


