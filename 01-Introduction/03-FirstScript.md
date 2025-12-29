# First Selenium Script

## Your First Automation Script

### Java Example
```java
package com.selenium.basics;

import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import io.github.bonigarcia.wdm.WebDriverManager;

public class FirstSeleniumTest {
    public static void main(String[] args) {
        // Setup ChromeDriver
        WebDriverManager.chromedriver().setup();
        
        // Create WebDriver instance
        WebDriver driver = new ChromeDriver();
        
        // Navigate to URL
        driver.get("https://www.google.com");
        
        // Get page title
        String title = driver.getTitle();
        System.out.println("Page Title: " + title);
        
        // Get current URL
        String currentUrl = driver.getCurrentUrl();
        System.out.println("Current URL: " + currentUrl);
        
        // Get page source
        String pageSource = driver.getPageSource();
        System.out.println("Page Source Length: " + pageSource.length());
        
        // Close browser
        driver.quit();
    }
}
```

### Python Example
```python
from selenium import webdriver
from webdriver_manager.chrome import ChromeDriverManager
from selenium.webdriver.chrome.service import Service

def first_selenium_test():
    # Setup ChromeDriver
    service = Service(ChromeDriverManager().install())
    
    # Create WebDriver instance
    driver = webdriver.Chrome(service=service)
    
    # Navigate to URL
    driver.get("https://www.google.com")
    
    # Get page title
    title = driver.title
    print(f"Page Title: {title}")
    
    # Get current URL
    current_url = driver.current_url
    print(f"Current URL: {current_url}")
    
    # Get page source
    page_source = driver.page_source
    print(f"Page Source Length: {len(page_source)}")
    
    # Close browser
    driver.quit()

if __name__ == "__main__":
    first_selenium_test()
```

---

## Understanding the Script

### 1. WebDriver Setup
```java
// Java
WebDriverManager.chromedriver().setup();
WebDriver driver = new ChromeDriver();
```
```python
# Python
service = Service(ChromeDriverManager().install())
driver = webdriver.Chrome(service=service)
```
- Initializes the browser driver
- Creates a WebDriver instance
- Opens the browser window

### 2. Navigation
```java
driver.get("https://www.google.com");
```
- Navigates to the specified URL
- Waits for the page to load

### 3. Getting Page Information
```java
String title = driver.getTitle();           // Page title
String url = driver.getCurrentUrl();        // Current URL
String source = driver.getPageSource();     // HTML source
```

### 4. Closing the Browser
```java
driver.close();  // Closes current window
driver.quit();   // Closes all windows and ends session
```

---

## Complete Example with Element Interaction

### Java
```java
package com.selenium.basics;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import io.github.bonigarcia.wdm.WebDriverManager;

public class GoogleSearchTest {
    public static void main(String[] args) throws InterruptedException {
        // Setup
        WebDriverManager.chromedriver().setup();
        WebDriver driver = new ChromeDriver();
        
        try {
            // Navigate to Google
            driver.get("https://www.google.com");
            
            // Maximize window
            driver.manage().window().maximize();
            
            // Find search box and enter text
            WebElement searchBox = driver.findElement(By.name("q"));
            searchBox.sendKeys("Selenium WebDriver");
            
            // Submit the form
            searchBox.submit();
            
            // Wait for results
            Thread.sleep(2000);
            
            // Print title
            System.out.println("Page Title: " + driver.getTitle());
            
        } catch (Exception e) {
            e.printStackTrace();
        } finally {
            // Close browser
            driver.quit();
        }
    }
}
```

### Python
```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager
import time

def google_search_test():
    # Setup
    service = Service(ChromeDriverManager().install())
    driver = webdriver.Chrome(service=service)
    
    try:
        # Navigate to Google
        driver.get("https://www.google.com")
        
        # Maximize window
        driver.maximize_window()
        
        # Find search box and enter text
        search_box = driver.find_element(By.NAME, "q")
        search_box.send_keys("Selenium WebDriver")
        
        # Submit the form
        search_box.submit()
        
        # Wait for results
        time.sleep(2)
        
        # Print title
        print(f"Page Title: {driver.title}")
        
    except Exception as e:
        print(f"Error: {e}")
    finally:
        # Close browser
        driver.quit()

if __name__ == "__main__":
    google_search_test()
```

---

## Browser Options and Configurations

### Chrome Options

**Java:**
```java
import org.openqa.selenium.chrome.ChromeOptions;

ChromeOptions options = new ChromeOptions();

// Headless mode
options.addArguments("--headless");

// Disable notifications
options.addArguments("--disable-notifications");

// Start maximized
options.addArguments("--start-maximized");

// Disable extensions
options.addArguments("--disable-extensions");

// Incognito mode
options.addArguments("--incognito");

WebDriver driver = new ChromeDriver(options);
```

**Python:**
```python
from selenium.webdriver.chrome.options import Options

options = Options()

# Headless mode
options.add_argument("--headless")

# Disable notifications
options.add_argument("--disable-notifications")

# Start maximized
options.add_argument("--start-maximized")

# Disable extensions
options.add_argument("--disable-extensions")

# Incognito mode
options.add_argument("--incognito")

driver = webdriver.Chrome(service=service, options=options)
```

### Firefox Options

**Java:**
```java
import org.openqa.selenium.firefox.FirefoxOptions;

FirefoxOptions options = new FirefoxOptions();
options.addArguments("--headless");
options.addArguments("--private");

WebDriver driver = new FirefoxDriver(options);
```

**Python:**
```python
from selenium.webdriver.firefox.options import Options

options = Options()
options.add_argument("--headless")
options.add_argument("--private")

driver = webdriver.Firefox(service=service, options=options)
```

---

## Error Handling

### Java with Try-Catch
```java
public class ErrorHandlingExample {
    public static void main(String[] args) {
        WebDriver driver = null;
        
        try {
            WebDriverManager.chromedriver().setup();
            driver = new ChromeDriver();
            driver.get("https://www.google.com");
            
            // Your test code here
            
        } catch (NoSuchElementException e) {
            System.out.println("Element not found: " + e.getMessage());
        } catch (TimeoutException e) {
            System.out.println("Timeout occurred: " + e.getMessage());
        } catch (Exception e) {
            System.out.println("Error: " + e.getMessage());
        } finally {
            if (driver != null) {
                driver.quit();
            }
        }
    }
}
```

### Python with Try-Except
```python
def error_handling_example():
    driver = None
    
    try:
        service = Service(ChromeDriverManager().install())
        driver = webdriver.Chrome(service=service)
        driver.get("https://www.google.com")
        
        # Your test code here
        
    except NoSuchElementException as e:
        print(f"Element not found: {e}")
    except TimeoutException as e:
        print(f"Timeout occurred: {e}")
    except Exception as e:
        print(f"Error: {e}")
    finally:
        if driver:
            driver.quit()
```

---

## 📝 Interview Questions

### Q1: What is the difference between driver.close() and driver.quit()?
**Answer**:
- **close()**: Closes the current browser window only. If multiple windows are open, it closes only the window in focus.
- **quit()**: Closes all browser windows and ends the WebDriver session. Recommended to use in finally block.

### Q2: What is the difference between get() and navigate().to()?
**Answer**:
- **get()**: Waits for the page to load completely before proceeding
- **navigate().to()**: Part of navigation interface, allows forward, back, refresh operations
- Functionality-wise, both navigate to a URL, but navigate() provides more navigation methods

```java
driver.get("https://www.google.com");
// vs
driver.navigate().to("https://www.google.com");
driver.navigate().back();
driver.navigate().forward();
driver.navigate().refresh();
```

### Q3: What are ChromeOptions and why are they used?
**Answer**: ChromeOptions class is used to customize and configure Chrome browser behavior:
- Run in headless mode
- Disable notifications/pop-ups
- Set download directory
- Add extensions
- Set browser preferences

### Q4: How do you maximize browser window in Selenium?
**Answer**:
```java
driver.manage().window().maximize();
// Or set specific size
driver.manage().window().setSize(new Dimension(1920, 1080));
```

### Q5: What is the purpose of WebDriverManager?
**Answer**: WebDriverManager automatically:
- Downloads the appropriate browser driver
- Matches driver version with browser version
- Sets system property for driver path
- Eliminates manual driver management

### Q6: How to run Selenium tests in headless mode?
**Answer**:
```java
ChromeOptions options = new ChromeOptions();
options.addArguments("--headless");
WebDriver driver = new ChromeDriver(options);
```
Benefits: Faster execution, no GUI overhead, suitable for CI/CD

---

## 🎯 Practice Exercise
1. Write a script to open Amazon, print the title, and close the browser
2. Create a script that opens a website in headless mode
3. Write a script that maximizes the window, navigates to three different websites using navigate() methods
4. Implement proper error handling in your scripts
5. Create a reusable method to initialize WebDriver with different browsers

**Next**: [WebDriver Architecture](../02-WebDriver-Basics/01-WebDriver-Architecture.md)
