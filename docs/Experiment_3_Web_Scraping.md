# Experiment 3: Web Scraping

**Date:** October 5, 2025

---

## 1. AIM

To perform web scraping on static and dynamic websites using Python libraries such as BeautifulSoup and Selenium to extract, parse, and process web data.

---

## 2. SOFTWARE REQUIREMENTS

### Hardware Requirements:
- Processor: Intel Core i3 or higher
- RAM: 4 GB or more (8 GB recommended for Selenium)
- Storage: 1 GB free space
- Internet Connection: Stable broadband connection

### Software Requirements:
- **Operating System:** Windows 10/11, macOS, or Linux
- **Python:** Version 3.8 or higher
- **Jupyter Notebook:** Version 6.0 or higher
- **Web Browser:** Google Chrome (for Selenium)
- **IDE:** VS Code, Anaconda Navigator, or Google Colab

### Python Libraries:
- **requests:** Version 2.26 or higher - For HTTP requests
- **beautifulsoup4:** Version 4.9 or higher - For HTML parsing
- **lxml:** Version 4.6 or higher - For XML/HTML processing
- **selenium:** Version 4.0 or higher - For dynamic content scraping
- **webdriver-manager:** Version 3.5 or higher - For automated driver management
- **pandas:** Version 1.3 or higher - For data organization

### Installation Command:
```bash
pip install requests beautifulsoup4 lxml selenium webdriver-manager pandas
```

### Additional Requirements (for Selenium):
- **ChromeDriver:** Automatically managed by webdriver-manager
- **Google Chrome Browser:** Latest version

---

## 3. THEORY

### 3.1 Introduction to Web Scraping

Web scraping is the automated process of extracting data from websites. It involves fetching web pages, parsing HTML/XML content, and extracting relevant information for analysis, storage, or further processing. Web scraping is essential for data collection when APIs are unavailable or insufficient.

### 3.2 Types of Websites

#### **3.2.1 Static Websites**

**Characteristics:**
- Content is pre-rendered on the server
- HTML is directly available in page source
- Content doesn't change without page reload
- Faster to load and scrape
- No JavaScript execution required

**Examples:** News articles, blogs, documentation pages, simple e-commerce product pages

**Scraping Approach:**
- Use HTTP libraries (requests) to fetch HTML
- Parse HTML with BeautifulSoup or lxml
- Extract data using CSS selectors or XPath

#### **3.2.2 Dynamic Websites**

**Characteristics:**
- Content loaded via JavaScript/AJAX
- Initial HTML may be empty or incomplete
- Content appears after JavaScript execution
- May use infinite scrolling or lazy loading
- Requires browser rendering

**Examples:** Social media feeds, modern web applications, interactive dashboards, single-page applications (SPAs)

**Scraping Approach:**
- Use browser automation (Selenium, Playwright)
- Wait for JavaScript to execute and content to load
- Interact with elements (clicks, scrolls)
- Extract data after rendering

### 3.3 Static Website Scraping

#### **3.3.1 The requests Library**

The requests library provides a simple interface for making HTTP requests in Python.

**Key Features:**
- Simple API for GET/POST requests
- Handles cookies and sessions
- Supports authentication
- Automatic content decoding
- Connection pooling

**Common Methods:**
- `requests.get()` - Fetch web pages
- `requests.post()` - Submit forms
- `.text` - Get response as text
- `.content` - Get raw bytes
- `.json()` - Parse JSON responses
- `.status_code` - HTTP status code

**HTTP Status Codes:**
- 200: Success
- 404: Not Found
- 403: Forbidden
- 500: Server Error

#### **3.3.2 BeautifulSoup**

BeautifulSoup is a Python library for parsing HTML and XML documents, creating a parse tree for easy data extraction.

**Key Features:**
- Handles malformed HTML
- Multiple parsers (lxml, html.parser, html5lib)
- Intuitive navigation methods
- Powerful search capabilities
- Unicode support

**Parsing Methods:**
- `BeautifulSoup(html, 'lxml')` - Create soup object
- `find()` - Find first matching element
- `find_all()` - Find all matching elements
- `select()` - CSS selector queries
- `select_one()` - First CSS match

**Navigation:**
- `.parent`, `.children` - Tree navigation
- `.next_sibling`, `.previous_sibling` - Sibling navigation
- `.find_parent()`, `.find_parents()` - Parent search
- `.contents` - Direct children

**Data Extraction:**
- `.text` or `.get_text()` - Extract text content
- `.get('attribute')` or `['attribute']` - Get attribute values
- `.string` - Single string content
- `.stripped_strings` - Cleaned text generator

**Search Methods:**
- Search by tag name: `soup.find('div')`
- Search by class: `soup.find(class_='content')`
- Search by id: `soup.find(id='main')`
- Search by attributes: `soup.find(attrs={'data-id': '123'})`
- CSS selectors: `soup.select('.class #id tag')`

### 3.4 Dynamic Website Scraping

#### **3.4.1 Selenium WebDriver**

Selenium is a browser automation framework that controls web browsers programmatically, enabling scraping of JavaScript-heavy websites.

**Key Features:**
- Real browser automation
- JavaScript execution support
- User interaction simulation
- Multiple browser support
- Screenshot capabilities

**Browser Drivers:**
- ChromeDriver (Chrome)
- GeckoDriver (Firefox)
- SafariDriver (Safari)
- EdgeDriver (Edge)

**WebDriver Setup:**
```python
from selenium import webdriver
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager

driver = webdriver.Chrome(service=Service(ChromeDriverManager().install()))
```

#### **3.4.2 Selenium Operations**

**Page Navigation:**
- `driver.get(url)` - Load webpage
- `driver.back()`, `driver.forward()` - Navigation
- `driver.refresh()` - Reload page
- `driver.current_url` - Get current URL

**Element Location:**
- `find_element(By.ID, 'id')` - By ID
- `find_element(By.CLASS_NAME, 'class')` - By class
- `find_element(By.TAG_NAME, 'tag')` - By tag
- `find_element(By.CSS_SELECTOR, 'selector')` - CSS
- `find_element(By.XPATH, 'xpath')` - XPath

**Element Interaction:**
- `.click()` - Click element
- `.send_keys(text)` - Type text
- `.clear()` - Clear input
- `.submit()` - Submit form
- `.text` - Get text content
- `.get_attribute(name)` - Get attribute

**Waiting Mechanisms:**

**Implicit Wait:**
- Global wait time for element appearance
- `driver.implicitly_wait(10)`

**Explicit Wait:**
- Wait for specific conditions
- More flexible and reliable
```python
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

element = WebDriverWait(driver, 10).until(
    EC.presence_of_element_located((By.ID, "myElement"))
)
```

**Common Expected Conditions:**
- `presence_of_element_located` - Element exists in DOM
- `visibility_of_element_located` - Element visible
- `element_to_be_clickable` - Element clickable
- `text_to_be_present_in_element` - Text appears

**Advanced Features:**
- Execute JavaScript: `driver.execute_script(script)`
- Handle alerts: `driver.switch_to.alert`
- Switch frames: `driver.switch_to.frame()`
- Manage windows: `driver.window_handles`
- Take screenshots: `driver.save_screenshot()`

#### **3.4.3 Handling Dynamic Content**

**Infinite Scrolling:**
```python
driver.execute_script("window.scrollTo(0, document.body.scrollHeight);")
time.sleep(2)  # Wait for content to load
```

**AJAX Requests:**
- Wait for elements to appear
- Use explicit waits
- Monitor network activity

**JavaScript-Rendered Content:**
- Let page fully load
- Wait for specific elements
- Use appropriate waits

### 3.5 Best Practices and Ethics

#### **3.5.1 Legal and Ethical Considerations**

**Respect robots.txt:**
- Check site's robots.txt file
- Follow crawl rules and restrictions
- Respect disallow directives

**Terms of Service:**
- Read and comply with website ToS
- Some sites explicitly prohibit scraping
- Violation may have legal consequences

**Rate Limiting:**
- Add delays between requests
- Avoid overwhelming servers
- Use `time.sleep()` appropriately
- Respect Crawl-Delay in robots.txt

**User Agent:**
- Identify your scraper properly
- Don't impersonate regular browsers maliciously
- Some sites block default user agents

#### **3.5.2 Technical Best Practices**

**Error Handling:**
- Handle connection errors
- Manage timeouts
- Check HTTP status codes
- Validate extracted data

**Data Storage:**
- Save data incrementally
- Use databases for large datasets
- Implement checkpoints
- Handle duplicates

**Performance:**
- Use connection pooling
- Implement concurrent requests carefully
- Cache responses when appropriate
- Minimize unnecessary requests

**Maintenance:**
- Websites change structure frequently
- Implement robust selectors
- Monitor for changes
- Log errors and warnings

### 3.6 Common Challenges

**Anti-Scraping Measures:**
- CAPTCHA systems
- IP blocking
- Rate limiting
- Dynamic class names
- Honeypot traps

**Solutions:**
- Rotate user agents
- Use proxies
- Implement delays
- Solve CAPTCHAs manually or via services
- Use headless browsers carefully

---

## 4. CONCLUSION

This experiment successfully demonstrated web scraping techniques for both static and dynamic websites using Python.

### Key Learnings:

**Static Website Scraping:**
- The requests library efficiently fetches HTML content
- BeautifulSoup provides powerful HTML parsing capabilities
- CSS selectors and find methods enable precise data extraction
- Static scraping is faster and more resource-efficient
- Suitable for content-heavy websites without JavaScript

**Dynamic Website Scraping:**
- Selenium enables automation of real browsers
- JavaScript-rendered content requires browser execution
- WebDriver provides comprehensive browser control
- Explicit waits ensure content loading before extraction
- Essential for modern web applications and SPAs

**Best Practices:**
- Always respect robots.txt and Terms of Service
- Implement proper error handling and retries
- Use appropriate delays to avoid server overload
- Validate and clean extracted data
- Store data efficiently for large-scale scraping

### Practical Applications:

1. **Data Collection:** Gathering data for research and analysis
2. **Price Monitoring:** Tracking product prices across e-commerce sites
3. **News Aggregation:** Collecting articles from multiple sources
4. **Market Research:** Competitor analysis and market trends
5. **Lead Generation:** Extracting business contact information
6. **Real Estate:** Property listings and price data
7. **Job Listings:** Aggregating job postings
8. **Social Media:** Public data collection (with API when available)

### Technical Skills Developed:

- HTTP request handling
- HTML/XML parsing
- CSS selector usage
- XPath expressions
- Browser automation
- Asynchronous content handling
- Data extraction and transformation
- Error handling and debugging

### Ethical Considerations:

Web scraping is a powerful tool but must be used responsibly. Always:
- Respect intellectual property rights
- Follow legal and ethical guidelines
- Consider using official APIs when available
- Implement rate limiting and courtesy delays
- Identify your scraper appropriately
- Handle personal data with care

This experiment provides foundational knowledge for automated data collection from the web, an essential skill in data science, research, and business intelligence.

---

**Signature:**

Student Name: ___________________

Roll No: ___________________

Date: ___________________

Faculty Signature: ___________________
