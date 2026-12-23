# S.A.M Mostafijur Rhaman

I’m an SQA engineer. I test web apps, Android apps and APIs through manual testing and automation. From 2022 to 2025, I tested web and mobile apps for 10+ freelance clients.

When a checkout step fails, I look at what the shopper sees, what the API returns and what actually changed in the database.

## Two examples of how I test

**[Shopping cart API · Python and SQLite](https://github.com/sammostafijurr/EverShop-Search-and-Cart-QA/tree/main/cart)**  
I built a local test around a cart holding the last three items in stock. When I changed the quantity to four, the API returned HTTP 409. I queried SQLite to confirm the quantity stayed at three and the total stayed at $37.50. [See all 17 checks and their results](https://github.com/sammostafijurr/EverShop-Search-and-Cart-QA/blob/main/evidence/cart.txt).

**[EverShop product search · Manual testing](https://github.com/sammostafijurr/EverShop-Search-and-Cart-QA)**  
I tested what happens when a shopper searches for “vase” and quickly switches to “cup”. In an isolated test, the slower “vase” response overwrote the newer suggestions. I still need to confirm this in a live browser. The [issue report](https://github.com/sammostafijurr/EverShop-Search-and-Cart-QA/blob/main/docs/findings.md) includes the steps to reproduce the result. The [Excel workbook](https://github.com/sammostafijurr/EverShop-Search-and-Cart-QA/blob/main/reports/EverShop-Manual-Testing.xlsx) tracks all 52 cases.

## More testing work

| Project | What I tested |
| --- | --- |
| [Kahoot! on Android](https://github.com/sammostafijurr/Kahoot-Appium-Android-Testing) | Login and logout with Appium, Java and TestNG. [Six manual cases](https://github.com/sammostafijurr/Kahoot-Appium-Android-Testing/blob/main/docs/manual-checks.md) cover invalid credentials, offline recovery and access after logout. |
| [6PM storefront](https://github.com/sammostafijurr/selenium_webTesing_6PM_java) | Search, account forms and navigation with Selenium WebDriver. Page objects keep the browser actions separate from the TestNG scenarios. |
| [AlAdhan API](https://github.com/sammostafijurr/RestAssured_AladhanAPi_Test) | HTTP status checks for calendar and prayer time requests using Java and REST Assured. |

[Connect with me on LinkedIn](https://www.linkedin.com/in/s-a-m-mostafijur-rhaman-43652b227/)
