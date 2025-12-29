# Page Object Model (POM)

## What is Page Object Model?
Page Object Model is a design pattern that creates an object repository for web elements. Each web page has a corresponding Page Class that contains web elements and methods to interact with them.

## Why Use POM?

### Advantages
✅ **Maintainability**: Changes in UI require updates in only one place
✅ **Reusability**: Page objects can be reused across multiple tests
✅ **Readability**: Test code is more readable and clean
✅ **Separation of Concerns**: Test logic separated from page elements
✅ **Reduced Code Duplication**: Common actions defined once

### Without POM (Bad Practice)
```java
public class LoginTest {
    @Test
    public void testLogin() {
        driver.findElement(By.id("username")).sendKeys("user");
        driver.findElement(By.id("password")).sendKeys("pass");
        driver.findElement(By.id("loginBtn")).click();
        // Element locators scattered in test
        // Hard to maintain
    }
}
```

### With POM (Good Practice)
```java
public class LoginTest {
    @Test
    public void testLogin() {
        LoginPage loginPage = new LoginPage(driver);
        loginPage.login("user", "pass");
        // Clean, readable, maintainable
    }
}
```

---

## POM Structure

### Basic Structure
```
src/
├── main/
│   └── java/
│       └── pages/
│           ├── LoginPage.java
│           ├── HomePage.java
│           └── BasePage.java
└── test/
    └── java/
        └── tests/
            ├── LoginTest.java
            └── BaseTest.java
```

---

## Implementation

### 1. Simple Page Object Model

**LoginPage.java (Java)**
```java
package pages;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;

public class LoginPage {
    // WebDriver instance
    private WebDriver driver;
    
    // Locators
    private By usernameField = By.id("username");
    private By passwordField = By.id("password");
    private By loginButton = By.id("loginBtn");
    private By errorMessage = By.id("error");
    
    // Constructor
    public LoginPage(WebDriver driver) {
        this.driver = driver;
    }
    
    // Page Methods
    public void enterUsername(String username) {
        driver.findElement(usernameField).sendKeys(username);
    }
    
    public void enterPassword(String password) {
        driver.findElement(passwordField).sendKeys(password);
    }
    
    public void clickLogin() {
        driver.findElement(loginButton).click();
    }
    
    public String getErrorMessage() {
        return driver.findElement(errorMessage).getText();
    }
    
    // Combined action method
    public void login(String username, String password) {
        enterUsername(username);
        enterPassword(password);
        clickLogin();
    }
}
```

**login_page.py (Python)**
```python
from selenium.webdriver.common.by import By

class LoginPage:
    # Locators
    USERNAME_FIELD = (By.ID, "username")
    PASSWORD_FIELD = (By.ID, "password")
    LOGIN_BUTTON = (By.ID, "loginBtn")
    ERROR_MESSAGE = (By.ID, "error")
    
    def __init__(self, driver):
        self.driver = driver
    
    def enter_username(self, username):
        self.driver.find_element(*self.USERNAME_FIELD).send_keys(username)
    
    def enter_password(self, password):
        self.driver.find_element(*self.PASSWORD_FIELD).send_keys(password)
    
    def click_login(self):
        self.driver.find_element(*self.LOGIN_BUTTON).click()
    
    def get_error_message(self):
        return self.driver.find_element(*self.ERROR_MESSAGE).text
    
    def login(self, username, password):
        self.enter_username(username)
        self.enter_password(password)
        self.click_login()
```

---

### 2. POM with PageFactory (Java)

**Recommended for Java - Uses @FindBy annotations**

**LoginPage.java**
```java
package pages;

import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.support.FindBy;
import org.openqa.selenium.support.PageFactory;

public class LoginPage {
    private WebDriver driver;
    
    // Elements using @FindBy
    @FindBy(id = "username")
    private WebElement usernameField;
    
    @FindBy(id = "password")
    private WebElement passwordField;
    
    @FindBy(id = "loginBtn")
    private WebElement loginButton;
    
    @FindBy(id = "error")
    private WebElement errorMessage;
    
    @FindBy(xpath = "//a[text()='Forgot Password?']")
    private WebElement forgotPasswordLink;
    
    @FindBy(css = ".remember-me")
    private WebElement rememberMeCheckbox;
    
    // Constructor
    public LoginPage(WebDriver driver) {
        this.driver = driver;
        PageFactory.initElements(driver, this);
    }
    
    // Actions
    public void enterUsername(String username) {
        usernameField.clear();
        usernameField.sendKeys(username);
    }
    
    public void enterPassword(String password) {
        passwordField.clear();
        passwordField.sendKeys(password);
    }
    
    public HomePage clickLogin() {
        loginButton.click();
        return new HomePage(driver);
    }
    
    public String getErrorMessage() {
        return errorMessage.getText();
    }
    
    public void clickForgotPassword() {
        forgotPasswordLink.click();
    }
    
    public void checkRememberMe() {
        if (!rememberMeCheckbox.isSelected()) {
            rememberMeCheckbox.click();
        }
    }
    
    // High-level action
    public HomePage login(String username, String password) {
        enterUsername(username);
        enterPassword(password);
        return clickLogin();
    }
    
    public HomePage loginWithRememberMe(String username, String password) {
        enterUsername(username);
        enterPassword(password);
        checkRememberMe();
        return clickLogin();
    }
}
```

---

### 3. Base Page Class

**BasePage.java**
```java
package pages;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.openqa.selenium.support.ui.WebDriverWait;
import java.time.Duration;

public class BasePage {
    protected WebDriver driver;
    protected WebDriverWait wait;
    
    public BasePage(WebDriver driver) {
        this.driver = driver;
        this.wait = new WebDriverWait(driver, Duration.ofSeconds(10));
    }
    
    // Common methods
    protected void click(WebElement element) {
        wait.until(ExpectedConditions.elementToBeClickable(element));
        element.click();
    }
    
    protected void type(WebElement element, String text) {
        wait.until(ExpectedConditions.visibilityOf(element));
        element.clear();
        element.sendKeys(text);
    }
    
    protected String getText(WebElement element) {
        wait.until(ExpectedConditions.visibilityOf(element));
        return element.getText();
    }
    
    protected boolean isDisplayed(WebElement element) {
        try {
            return element.isDisplayed();
        } catch (Exception e) {
            return false;
        }
    }
    
    protected void waitForElement(WebElement element) {
        wait.until(ExpectedConditions.visibilityOf(element));
    }
    
    protected void waitForElementToDisappear(By locator) {
        wait.until(ExpectedConditions.invisibilityOfElementLocated(locator));
    }
}
```

**base_page.py**
```python
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

class BasePage:
    def __init__(self, driver):
        self.driver = driver
        self.wait = WebDriverWait(driver, 10)
    
    def click(self, locator):
        element = self.wait.until(EC.element_to_be_clickable(locator))
        element.click()
    
    def type(self, locator, text):
        element = self.wait.until(EC.visibility_of_element_located(locator))
        element.clear()
        element.send_keys(text)
    
    def get_text(self, locator):
        element = self.wait.until(EC.visibility_of_element_located(locator))
        return element.text
    
    def is_displayed(self, locator):
        try:
            return self.driver.find_element(*locator).is_displayed()
        except:
            return False
    
    def wait_for_element(self, locator):
        self.wait.until(EC.visibility_of_element_located(locator))
```

---

### 4. Complete Example

**HomePage.java**
```java
package pages;

import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.support.FindBy;
import org.openqa.selenium.support.PageFactory;

public class HomePage extends BasePage {
    
    @FindBy(id = "welcomeMessage")
    private WebElement welcomeMessage;
    
    @FindBy(linkText = "Logout")
    private WebElement logoutButton;
    
    @FindBy(id = "searchBox")
    private WebElement searchBox;
    
    @FindBy(className = "user-profile")
    private WebElement userProfile;
    
    public HomePage(WebDriver driver) {
        super(driver);
        PageFactory.initElements(driver, this);
    }
    
    public String getWelcomeMessage() {
        return getText(welcomeMessage);
    }
    
    public boolean isLogoutDisplayed() {
        return isDisplayed(logoutButton);
    }
    
    public LoginPage logout() {
        click(logoutButton);
        return new LoginPage(driver);
    }
    
    public void search(String searchTerm) {
        type(searchBox, searchTerm);
        searchBox.submit();
    }
    
    public String getUserProfileName() {
        return getText(userProfile);
    }
}
```

**LoginTest.java**
```java
package tests;

import org.testng.annotations.Test;
import org.testng.Assert;
import pages.LoginPage;
import pages.HomePage;

public class LoginTest extends BaseTest {
    
    @Test(priority = 1)
    public void testValidLogin() {
        LoginPage loginPage = new LoginPage(driver);
        HomePage homePage = loginPage.login("validuser", "validpass");
        
        Assert.assertTrue(homePage.isLogoutDisplayed(), 
            "Logout button should be displayed");
        Assert.assertTrue(homePage.getWelcomeMessage().contains("Welcome"),
            "Welcome message should be displayed");
    }
    
    @Test(priority = 2)
    public void testInvalidLogin() {
        LoginPage loginPage = new LoginPage(driver);
        loginPage.login("invaliduser", "invalidpass");
        
        String errorMsg = loginPage.getErrorMessage();
        Assert.assertEquals(errorMsg, "Invalid credentials", 
            "Error message should match");
    }
    
    @Test(priority = 3)
    public void testLoginWithRememberMe() {
        LoginPage loginPage = new LoginPage(driver);
        HomePage homePage = loginPage.loginWithRememberMe("user", "pass");
        
        Assert.assertTrue(homePage.isLogoutDisplayed());
    }
}
```

---

## Advanced POM Patterns

### 1. POM with Fluent Interface

```java
public class LoginPage {
    // ... elements ...
    
    public LoginPage enterUsername(String username) {
        usernameField.sendKeys(username);
        return this;  // Return self for chaining
    }
    
    public LoginPage enterPassword(String password) {
        passwordField.sendKeys(password);
        return this;
    }
    
    public HomePage submit() {
        loginButton.click();
        return new HomePage(driver);
    }
}

// Usage - Method chaining
HomePage homePage = new LoginPage(driver)
    .enterUsername("user")
    .enterPassword("pass")
    .submit();
```

---

### 2. POM with LoadableComponent

```java
import org.openqa.selenium.support.ui.LoadableComponent;

public class LoginPage extends LoadableComponent<LoginPage> {
    private WebDriver driver;
    private String url = "https://example.com/login";
    
    @FindBy(id = "username")
    private WebElement usernameField;
    
    public LoginPage(WebDriver driver) {
        this.driver = driver;
        PageFactory.initElements(driver, this);
    }
    
    @Override
    protected void load() {
        driver.get(url);
    }
    
    @Override
    protected void isLoaded() throws Error {
        String currentUrl = driver.getCurrentUrl();
        Assert.assertTrue(currentUrl.contains("login"), 
            "Not on login page");
        Assert.assertTrue(usernameField.isDisplayed(), 
            "Username field not displayed");
    }
    
    // ... other methods ...
}

// Usage
LoginPage loginPage = new LoginPage(driver).get();  // Loads and validates
```

---

## POM Best Practices

### ✅ DO:
1. **One Page Class per Page**: Create separate class for each page
2. **Keep Methods Public, Elements Private**: Encapsulation
3. **Use Meaningful Names**: Clear method and variable names
4. **Return New Page Objects**: Methods returning navigation should return new page
5. **Use Base Page**: Common functionality in base class
6. **Page Validation**: Verify page loaded correctly
7. **Avoid Assertions in Page Objects**: Keep assertions in tests
8. **Use PageFactory** (Java): Simplifies element initialization

### ❌ DON'T:
1. Don't put test logic in page objects
2. Don't use Thread.sleep()
3. Don't make elements public
4. Don't create God classes (too many responsibilities)
5. Don't duplicate code across pages
6. Don't hard-code test data in pages

---

## Directory Structure Example

```
selenium-framework/
├── src/
│   ├── main/
│   │   └── java/
│   │       ├── pages/
│   │       │   ├── BasePage.java
│   │       │   ├── LoginPage.java
│   │       │   ├── HomePage.java
│   │       │   └── ProductPage.java
│   │       └── utils/
│   │           ├── ConfigReader.java
│   │           └── DriverManager.java
│   └── test/
│       └── java/
│           ├── tests/
│           │   ├── BaseTest.java
│           │   ├── LoginTest.java
│           │   └── ProductTest.java
│           └── testdata/
│               └── TestData.java
├── test-output/
├── pom.xml
└── testng.xml
```

---

## 📝 Interview Questions

### Q1: What is Page Object Model?
**Answer**: POM is a design pattern where:
- Each web page has a corresponding page class
- Page class contains web elements and methods
- Test logic is separated from page elements
- Improves maintainability and reusability

### Q2: What are the advantages of POM?
**Answer**:
- Easy maintenance
- Code reusability
- Better readability
- Separation of concerns
- Reduced code duplication
- Easy to update when UI changes

### Q3: What is PageFactory in Selenium?
**Answer**: PageFactory is a class that supports POM by:
- Initializing web elements using @FindBy annotations
- Implements lazy initialization
- Makes code more readable
- Simplifies element declaration

### Q4: Difference between POM and PageFactory?
**Answer**:
| POM without PageFactory | POM with PageFactory |
|------------------------|---------------------|
| Manual element initialization | Automatic initialization |
| By locators | @FindBy annotations |
| More boilerplate code | Cleaner code |
| Elements found when accessed | Lazy initialization |

### Q5: What is @FindBy annotation?
**Answer**: @FindBy is used to locate elements in PageFactory:
```java
@FindBy(id = "username")
@FindBy(name = "email")
@FindBy(className = "btn")
@FindBy(xpath = "//button")
@FindBy(css = "#submit")
@FindBy(linkText = "Login")
```

### Q6: How to initialize PageFactory?
**Answer**:
```java
public LoginPage(WebDriver driver) {
    this.driver = driver;
    PageFactory.initElements(driver, this);
}
```

### Q7: Should assertions be in Page Objects?
**Answer**: NO. Page objects should only:
- Locate elements
- Perform actions
- Return data or new page objects

Assertions should be in test classes.

### Q8: What is the purpose of BasePage?
**Answer**: BasePage contains:
- Common methods used across all pages
- Reusable wait methods
- Common utilities
- Reduces code duplication

### Q9: How to handle page navigation in POM?
**Answer**: Methods that navigate should return new page objects:
```java
public HomePage clickLogin() {
    loginButton.click();
    return new HomePage(driver);
}
```

### Q10: What is LoadableComponent?
**Answer**: LoadableComponent is an abstract class that:
- Ensures page is loaded correctly
- Provides load() method to load the page
- Provides isLoaded() method to verify page
- Adds validation layer to POM

---

## 🎯 Practice Exercise
1. Create page objects for a login flow (Login → Home → Logout)
2. Implement BasePage with common methods
3. Convert existing tests to use POM
4. Implement POM with PageFactory
5. Create a complete test suite using POM pattern
6. Add page validation in LoadableComponent

**Next**: [Data-Driven Testing](03-Data-Driven-Testing.md)
