# Selenium Setup and Configuration

## Installation Guide

### Prerequisites
- Java JDK 8 or higher (for Java)
- Python 3.x (for Python)
- IDE (Eclipse, IntelliJ IDEA, PyCharm, VS Code)
- Web Browser (Chrome, Firefox, Edge)

---

## Setup for Java

### Step 1: Install Java JDK
```bash
# Verify Java installation
java -version
javac -version
```

### Step 2: Install IDE
- **Eclipse**: Download from eclipse.org
- **IntelliJ IDEA**: Download from jetbrains.com

### Step 3: Create Maven Project
```xml
<!-- pom.xml -->
<dependencies>
    <!-- Selenium Java -->
    <dependency>
        <groupId>org.seleniumhq.selenium</groupId>
        <artifactId>selenium-java</artifactId>
        <version>4.15.0</version>
    </dependency>
    
    <!-- WebDriver Manager -->
    <dependency>
        <groupId>io.github.bonigarcia</groupId>
        <artifactId>webdrivermanager</artifactId>
        <version>5.6.2</version>
    </dependency>
    
    <!-- TestNG -->
    <dependency>
        <groupId>org.testng</groupId>
        <artifactId>testng</artifactId>
        <version>7.8.0</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

### Step 4: Download Browser Drivers

#### Option 1: Manual Download
- **ChromeDriver**: https://chromedriver.chromium.org/
- **GeckoDriver** (Firefox): https://github.com/mozilla/geckodriver/releases
- **EdgeDriver**: https://developer.microsoft.com/en-us/microsoft-edge/tools/webdriver/

#### Option 2: WebDriverManager (Recommended)
```java
import io.github.bonigarcia.wdm.WebDriverManager;

WebDriverManager.chromedriver().setup();
WebDriver driver = new ChromeDriver();
```

---

## Setup for Python

### Step 1: Install Python
```bash
# Verify Python installation
python --version
pip --version
```

### Step 2: Install Selenium
```bash
# Install Selenium
pip install selenium

# Install WebDriver Manager
pip install webdriver-manager

# Install pytest (optional)
pip install pytest
```

### Step 3: Create requirements.txt
```text
selenium==4.15.0
webdriver-manager==4.0.1
pytest==7.4.3
pytest-html==4.1.1
```

Install all dependencies:
```bash
pip install -r requirements.txt
```

---

## Browser Driver Configuration

### Chrome Driver Setup

**Java:**
```java
import io.github.bonigarcia.wdm.WebDriverManager;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;

public class ChromeSetup {
    public static void main(String[] args) {
        // Automatic driver management
        WebDriverManager.chromedriver().setup();
        
        WebDriver driver = new ChromeDriver();
        driver.get("https://www.google.com");
        driver.quit();
    }
}
```

**Python:**
```python
from selenium import webdriver
from webdriver_manager.chrome import ChromeDriverManager
from selenium.webdriver.chrome.service import Service

# Automatic driver management
service = Service(ChromeDriverManager().install())
driver = webdriver.Chrome(service=service)

driver.get("https://www.google.com")
driver.quit()
```

### Firefox Driver Setup

**Java:**
```java
import io.github.bonigarcia.wdm.WebDriverManager;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.firefox.FirefoxDriver;

WebDriverManager.firefoxdriver().setup();
WebDriver driver = new FirefoxDriver();
```

**Python:**
```python
from selenium import webdriver
from webdriver_manager.firefox import GeckoDriverManager
from selenium.webdriver.firefox.service import Service

service = Service(GeckoDriverManager().install())
driver = webdriver.Firefox(service=service)
```

### Edge Driver Setup

**Java:**
```java
WebDriverManager.edgedriver().setup();
WebDriver driver = new EdgeDriver();
```

**Python:**
```python
from selenium import webdriver
from webdriver_manager.microsoft import EdgeChromiumDriverManager
from selenium.webdriver.edge.service import Service

service = Service(EdgeChromiumDriverManager().install())
driver = webdriver.Edge(service=service)
```

---

## Project Structure (Best Practice)

### Java Maven Project
```
selenium-project/
├── src/
│   ├── main/
│   │   └── java/
│   │       ├── pages/
│   │       ├── utils/
│   │       └── config/
│   └── test/
│       └── java/
│           └── tests/
├── test-output/
├── drivers/
├── pom.xml
└── testng.xml
```

### Python Project
```
selenium-project/
├── pages/
├── tests/
├── utils/
├── drivers/
├── reports/
├── config/
├── requirements.txt
└── pytest.ini
```

---

## Environment Setup Verification

### Java Test Script
```java
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import io.github.bonigarcia.wdm.WebDriverManager;

public class SetupVerification {
    public static void main(String[] args) {
        WebDriverManager.chromedriver().setup();
        WebDriver driver = new ChromeDriver();
        
        driver.get("https://www.selenium.dev");
        System.out.println("Title: " + driver.getTitle());
        
        driver.quit();
        System.out.println("Setup verified successfully!");
    }
}
```

### Python Test Script
```python
from selenium import webdriver
from webdriver_manager.chrome import ChromeDriverManager
from selenium.webdriver.chrome.service import Service

def test_setup():
    service = Service(ChromeDriverManager().install())
    driver = webdriver.Chrome(service=service)
    
    driver.get("https://www.selenium.dev")
    print(f"Title: {driver.title}")
    
    driver.quit()
    print("Setup verified successfully!")

if __name__ == "__main__":
    test_setup()
```

---

## 📝 Interview Questions

### Q1: What is WebDriver in Selenium?
**Answer**: WebDriver is a web automation framework that allows you to execute tests against different browsers. It's an interface that provides methods to interact with web elements and browser operations.

### Q2: What are the different types of WebDrivers available?
**Answer**:
- ChromeDriver (for Google Chrome)
- GeckoDriver (for Mozilla Firefox)
- EdgeDriver (for Microsoft Edge)
- SafariDriver (for Safari)
- InternetExplorerDriver (for IE - deprecated)

### Q3: What is WebDriverManager and why use it?
**Answer**: WebDriverManager is a library that automatically manages browser drivers. Benefits:
- Automatically downloads the correct driver version
- No manual driver management needed
- Handles driver compatibility with browser versions
- Cross-platform support

### Q4: How do you handle different browser versions?
**Answer**: 
1. Use WebDriverManager for automatic version management
2. Manually download and specify driver path
3. Keep drivers updated regularly
4. Use Docker containers for consistent environments

### Q5: What is the difference between selenium-java and selenium-server?
**Answer**:
- **selenium-java**: Client library for writing Selenium tests in Java
- **selenium-server**: Standalone server for running Selenium Grid (distributed testing)

### Q6: How to set system property for WebDriver?
**Answer**:
```java
// Java
System.setProperty("webdriver.chrome.driver", "/path/to/chromedriver");
WebDriver driver = new ChromeDriver();
```
```python
# Python - using Service
from selenium.webdriver.chrome.service import Service
service = Service('/path/to/chromedriver')
driver = webdriver.Chrome(service=service)
```

---

## 🎯 Practice Exercise
1. Set up Selenium with Java/Python in your local environment
2. Create a simple test to open Google and print the page title
3. Run the same test on three different browsers
4. Create a Maven/pip project structure following best practices

**Next**: [First Selenium Script](03-FirstScript.md)
