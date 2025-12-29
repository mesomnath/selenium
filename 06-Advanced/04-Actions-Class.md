# Actions Class in Selenium

## What is Actions Class?

The **Actions** class in Selenium provides advanced user interactions like:
- Mouse actions (hover, click, drag-drop, right-click)
- Keyboard actions (key press, key combinations)
- Complex interactions (click and hold, double-click)

**Import:**
```java
import org.openqa.selenium.interactions.Actions;
```

---

## Creating Actions Object

**Java:**
```java
Actions actions = new Actions(driver);
```

**Python:**
```python
from selenium.webdriver import ActionChains

actions = ActionChains(driver)
```

---

## Mouse Actions

### 1. moveToElement() - Mouse Hover

Moves mouse to center of element.

**Java:**
```java
WebElement element = driver.findElement(By.id("menu"));
Actions actions = new Actions(driver);

actions.moveToElement(element).perform();
```

**Python:**
```python
element = driver.find_element(By.ID, "menu")
actions = ActionChains(driver)

actions.move_to_element(element).perform()
```

**Use Cases:**
- Dropdown menus
- Tooltips
- Hidden elements that appear on hover

**Example - Hover Menu:**
```java
@Test
public void testHoverMenu() {
    driver.get("https://example.com");
    
    Actions actions = new Actions(driver);
    
    // Hover over main menu
    WebElement mainMenu = driver.findElement(By.id("mainMenu"));
    actions.moveToElement(mainMenu).perform();
    
    // Wait for submenu to appear
    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
    WebElement submenu = wait.until(
        ExpectedConditions.visibilityOfElementLocated(By.id("submenu"))
    );
    
    // Click submenu item
    submenu.click();
}
```

---

### 2. click() - Click Element

**Java:**
```java
WebElement element = driver.findElement(By.id("button"));
actions.click(element).perform();

// Or click at current mouse position
actions.click().perform();
```

---

### 3. doubleClick() - Double Click

**Java:**
```java
WebElement element = driver.findElement(By.id("file"));
actions.doubleClick(element).perform();
```

**Python:**
```python
element = driver.find_element(By.ID, "file")
actions.double_click(element).perform()
```

**Example:**
```java
@Test
public void testDoubleClick() {
    driver.get("https://example.com/editor");
    
    WebElement word = driver.findElement(By.id("text"));
    
    Actions actions = new Actions(driver);
    actions.doubleClick(word).perform();  // Selects word
}
```

---

### 4. contextClick() - Right Click

**Java:**
```java
WebElement element = driver.findElement(By.id("file"));
actions.contextClick(element).perform();
```

**Example:**
```java
@Test
public void testRightClick() {
    driver.get("https://example.com");
    
    WebElement element = driver.findElement(By.id("image"));
    
    Actions actions = new Actions(driver);
    actions.contextClick(element).perform();
    
    // Click context menu option
    driver.findElement(By.linkText("Save Image")).click();
}
```

---

### 5. clickAndHold() - Press and Hold

**Java:**
```java
WebElement element = driver.findElement(By.id("draggable"));
actions.clickAndHold(element).perform();
```

---

### 6. release() - Release Mouse Button

**Java:**
```java
actions.release().perform();
```

---

### 7. dragAndDrop() - Drag and Drop

**Java:**
```java
WebElement source = driver.findElement(By.id("draggable"));
WebElement target = driver.findElement(By.id("droppable"));

actions.dragAndDrop(source, target).perform();
```

**Python:**
```python
source = driver.find_element(By.ID, "draggable")
target = driver.find_element(By.ID, "droppable")

actions.drag_and_drop(source, target).perform()
```

**Example:**
```java
@Test
public void testDragAndDrop() {
    driver.get("https://example.com/drag-drop");
    
    WebElement source = driver.findElement(By.id("source"));
    WebElement target = driver.findElement(By.id("target"));
    
    Actions actions = new Actions(driver);
    actions.dragAndDrop(source, target).perform();
    
    // Verify drop
    String targetText = target.getText();
    Assert.assertTrue(targetText.contains("Dropped"));
}
```

---

### 8. dragAndDropBy() - Drag by Offset

**Java:**
```java
WebElement slider = driver.findElement(By.id("slider"));

// Drag 100 pixels to right
actions.dragAndDropBy(slider, 100, 0).perform();
```

**Example - Slider:**
```java
@Test
public void testSlider() {
    driver.get("https://example.com/slider");
    
    WebElement slider = driver.findElement(By.id("priceSlider"));
    
    Actions actions = new Actions(driver);
    // Move slider 150 pixels right
    actions.dragAndDropBy(slider, 150, 0).perform();
    
    // Verify price changed
    String price = driver.findElement(By.id("price")).getText();
    System.out.println("Selected price: " + price);
}
```

---

### 9. moveByOffset() - Move Mouse by Pixels

**Java:**
```java
// Move 100 pixels right and 50 pixels down from current position
actions.moveByOffset(100, 50).perform();
```

---

## Keyboard Actions

### 1. sendKeys() - Type Text

**Java:**
```java
WebElement input = driver.findElement(By.id("search"));
actions.sendKeys(input, "Selenium").perform();

// Or send to currently focused element
actions.sendKeys("text").perform();
```

---

### 2. keyDown() - Press Key

**Java:**
```java
import org.openqa.selenium.Keys;

// Press SHIFT
actions.keyDown(Keys.SHIFT).perform();

// Press CTRL
actions.keyDown(Keys.CONTROL).perform();
```

---

### 3. keyUp() - Release Key

**Java:**
```java
actions.keyUp(Keys.SHIFT).perform();
```

---

### Keyboard Shortcuts

**Java:**
```java
// Select All (Ctrl+A)
actions.keyDown(Keys.CONTROL)
       .sendKeys("a")
       .keyUp(Keys.CONTROL)
       .perform();

// Copy (Ctrl+C)
actions.keyDown(Keys.CONTROL)
       .sendKeys("c")
       .keyUp(Keys.CONTROL)
       .perform();

// Paste (Ctrl+V)
actions.keyDown(Keys.CONTROL)
       .sendKeys("v")
       .keyUp(Keys.CONTROL)
       .perform();
```

**Example - Copy/Paste:**
```java
@Test
public void testCopyPaste() {
    driver.get("https://example.com/editor");
    
    WebElement sourceText = driver.findElement(By.id("source"));
    WebElement targetText = driver.findElement(By.id("target"));
    
    Actions actions = new Actions(driver);
    
    // Click source, select all, copy
    sourceText.click();
    actions.keyDown(Keys.CONTROL).sendKeys("a").keyUp(Keys.CONTROL).perform();
    actions.keyDown(Keys.CONTROL).sendKeys("c").keyUp(Keys.CONTROL).perform();
    
    // Click target, paste
    targetText.click();
    actions.keyDown(Keys.CONTROL).sendKeys("v").keyUp(Keys.CONTROL).perform();
    
    // Verify
    Assert.assertEquals(targetText.getAttribute("value"), 
                       sourceText.getAttribute("value"));
}
```

---

### Special Keys

**Java:**
```java
// ENTER
actions.sendKeys(Keys.ENTER).perform();

// TAB
actions.sendKeys(Keys.TAB).perform();

// ESCAPE
actions.sendKeys(Keys.ESCAPE).perform();

// BACKSPACE
actions.sendKeys(Keys.BACK_SPACE).perform();

// DELETE
actions.sendKeys(Keys.DELETE).perform();

// Arrow keys
actions.sendKeys(Keys.ARROW_UP).perform();
actions.sendKeys(Keys.ARROW_DOWN).perform();
actions.sendKeys(Keys.ARROW_LEFT).perform();
actions.sendKeys(Keys.ARROW_RIGHT).perform();

// Function keys
actions.sendKeys(Keys.F5).perform();  // Refresh

// PAGE_UP, PAGE_DOWN
actions.sendKeys(Keys.PAGE_UP).perform();
actions.sendKeys(Keys.PAGE_DOWN).perform();

// HOME, END
actions.sendKeys(Keys.HOME).perform();
actions.sendKeys(Keys.END).perform();
```

---

## Chaining Actions

Actions can be chained together.

**Java:**
```java
Actions actions = new Actions(driver);

actions.moveToElement(menu)
       .click()
       .moveToElement(submenu)
       .click()
       .perform();  // Execute all actions
```

**Important:** Always call `.perform()` at the end!

---

## Complete Examples

### 1. Dropdown Menu Navigation

```java
@Test
public void testDropdownMenu() {
    driver.get("https://example.com");
    
    Actions actions = new Actions(driver);
    
    // Hover over "Products"
    WebElement products = driver.findElement(By.linkText("Products"));
    actions.moveToElement(products).perform();
    
    // Wait for submenu
    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
    WebElement electronics = wait.until(
        ExpectedConditions.visibilityOfElementLocated(
            By.linkText("Electronics"))
    );
    
    // Hover over "Electronics"
    actions.moveToElement(electronics).perform();
    
    // Wait for sub-submenu
    WebElement laptops = wait.until(
        ExpectedConditions.visibilityOfElementLocated(
            By.linkText("Laptops"))
    );
    
    // Click "Laptops"
    laptops.click();
    
    Assert.assertTrue(driver.getCurrentUrl().contains("laptops"));
}
```

---

### 2. Drag and Drop

```java
@Test
public void testDragDrop() {
    driver.get("https://jqueryui.com/droppable/");
    
    // Switch to frame
    driver.switchTo().frame(0);
    
    WebElement draggable = driver.findElement(By.id("draggable"));
    WebElement droppable = driver.findElement(By.id("droppable"));
    
    Actions actions = new Actions(driver);
    actions.dragAndDrop(draggable, droppable).perform();
    
    // Verify
    String droppedText = droppable.getText();
    Assert.assertEquals(droppedText, "Dropped!");
    
    driver.switchTo().defaultContent();
}
```

---

### 3. Slider

```java
@Test
public void testSlider() {
    driver.get("https://jqueryui.com/slider/");
    
    driver.switchTo().frame(0);
    
    WebElement slider = driver.findElement(By.cssSelector(".ui-slider-handle"));
    
    Actions actions = new Actions(driver);
    
    // Drag slider to the right
    actions.clickAndHold(slider)
           .moveByOffset(100, 0)
           .release()
           .perform();
    
    driver.switchTo().defaultContent();
}
```

---

### 4. Right Click Context Menu

```java
@Test
public void testContextMenu() {
    driver.get("https://swisnl.github.io/jQuery-contextMenu/demo.html");
    
    WebElement rightClickArea = driver.findElement(
        By.cssSelector(".context-menu-one"));
    
    Actions actions = new Actions(driver);
    actions.contextClick(rightClickArea).perform();
    
    // Click menu option
    driver.findElement(By.cssSelector(".context-menu-icon-copy")).click();
    
    // Verify alert
    Alert alert = driver.switchTo().alert();
    String alertText = alert.getText();
    Assert.assertTrue(alertText.contains("copy"));
    alert.accept();
}
```

---

### 5. Resize Element

```java
@Test
public void testResize() {
    driver.get("https://jqueryui.com/resizable/");
    
    driver.switchTo().frame(0);
    
    WebElement resizeHandle = driver.findElement(
        By.cssSelector(".ui-resizable-se"));
    
    Actions actions = new Actions(driver);
    
    // Resize by dragging handle
    actions.clickAndHold(resizeHandle)
           .moveByOffset(100, 100)
           .release()
           .perform();
    
    driver.switchTo().defaultContent();
}
```

---

### 6. Multi-Select with CTRL

```java
@Test
public void testMultiSelect() {
    driver.get("https://example.com/multiselect");
    
    WebElement option1 = driver.findElement(By.xpath("//li[text()='Option 1']"));
    WebElement option3 = driver.findElement(By.xpath("//li[text()='Option 3']"));
    WebElement option5 = driver.findElement(By.xpath("//li[text()='Option 5']"));
    
    Actions actions = new Actions(driver);
    
    // Select multiple items with CTRL
    actions.click(option1).perform();
    
    actions.keyDown(Keys.CONTROL)
           .click(option3)
           .click(option5)
           .keyUp(Keys.CONTROL)
           .perform();
}
```

---

### 7. Tooltip

```java
@Test
public void testTooltip() {
    driver.get("https://jqueryui.com/tooltip/");
    
    driver.switchTo().frame(0);
    
    WebElement ageField = driver.findElement(By.id("age"));
    
    Actions actions = new Actions(driver);
    actions.moveToElement(ageField).perform();
    
    // Wait for tooltip
    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
    WebElement tooltip = wait.until(
        ExpectedConditions.visibilityOfElementLocated(By.className("ui-tooltip"))
    );
    
    String tooltipText = tooltip.getText();
    System.out.println("Tooltip: " + tooltipText);
    
    driver.switchTo().defaultContent();
}
```

---

## Python Examples

```python
from selenium import webdriver
from selenium.webdriver import ActionChains
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys

driver = webdriver.Chrome()
actions = ActionChains(driver)

# Hover
element = driver.find_element(By.ID, "menu")
actions.move_to_element(element).perform()

# Double click
actions.double_click(element).perform()

# Right click
actions.context_click(element).perform()

# Drag and drop
source = driver.find_element(By.ID, "source")
target = driver.find_element(By.ID, "target")
actions.drag_and_drop(source, target).perform()

# Keyboard shortcuts
actions.key_down(Keys.CONTROL).send_keys('a').key_up(Keys.CONTROL).perform()

# Chain actions
actions.move_to_element(menu).click().move_to_element(submenu).click().perform()

driver.quit()
```

---

## Best Practices

### ✅ DO:

1. **Always call perform()**
```java
actions.moveToElement(element).perform();  // Correct
```

2. **Use explicit waits with Actions**
```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
WebElement element = wait.until(
    ExpectedConditions.visibilityOfElementLocated(By.id("menu"))
);
actions.moveToElement(element).perform();
```

3. **Release keys after keyDown()**
```java
actions.keyDown(Keys.CONTROL).sendKeys("a").keyUp(Keys.CONTROL).perform();
```

---

### ❌ DON'T:

1. **Forget perform()**
```java
actions.moveToElement(element);  // Won't work!
```

2. **Chain unrelated actions**
```java
// Bad - too complex
actions.moveToElement(el1).click().moveToElement(el2).doubleClick()
       .contextClick(el3).perform();

// Better - separate logical actions
actions.moveToElement(el1).click().perform();
actions.moveToElement(el2).doubleClick().perform();
```

---

## 📝 Interview Questions

### Q1: What is Actions class in Selenium?
**Answer**: Actions class provides advanced user interactions like mouse hover, drag-drop, right-click, keyboard actions, etc.

### Q2: How to perform mouse hover in Selenium?
**Answer**:
```java
Actions actions = new Actions(driver);
actions.moveToElement(element).perform();
```

### Q3: How to perform drag and drop?
**Answer**:
```java
Actions actions = new Actions(driver);
actions.dragAndDrop(source, target).perform();
```

### Q4: How to right-click in Selenium?
**Answer**:
```java
actions.contextClick(element).perform();
```

### Q5: How to double-click?
**Answer**:
```java
actions.doubleClick(element).perform();
```

### Q6: How to perform Ctrl+A (Select All)?
**Answer**:
```java
actions.keyDown(Keys.CONTROL).sendKeys("a").keyUp(Keys.CONTROL).perform();
```

### Q7: What happens if you forget perform()?
**Answer**: Actions won't be executed. `perform()` is mandatory to trigger actions.

### Q8: Difference between click() and Actions click()?
**Answer**:
- `element.click()` - Direct WebElement click
- `actions.click(element)` - Part of action chain, more control

### Q9: How to move slider in Selenium?
**Answer**:
```java
actions.dragAndDropBy(slider, xOffset, yOffset).perform();
```

### Q10: Can we chain multiple actions?
**Answer**: Yes:
```java
actions.moveToElement(menu).click().moveToElement(submenu).click().perform();
```

---

## 🎯 Practice Exercise
1. Hover over dropdown menu and click submenu
2. Perform drag and drop
3. Right-click and select context menu option
4. Use keyboard shortcuts (Ctrl+A, Ctrl+C, Ctrl+V)
5. Move a slider element

**Next**: [JavaScript Executor](05-JavaScript-Executor.md)
