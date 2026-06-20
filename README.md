[Flipkart Email Scraper](https://apify.com/scraper-mind/flipkart-email-scraper?fpr=data)

## Flipkart Email Scraper - Fast, Accurate & Affordable ⚡️👌

Unlock the power of **Flipkart email scraping** with the **Flipkart Email Scraper**! Fast, Accurate & Affordable ⚡️👌, this tool is designed to help you collect **Flipkart emails** based on specified keywords, ideal for marketers, researchers, and businesses looking to expand their reach.

---

### 🔍 Key Features

- **Keyword-Based Search:** Enter keywords like "john", "marketing", and more to find specific **Flipkart email** addresses.
- **Location Filtering:** Refine results by specifying the location.
- **Platform Selection:** Specifically scrapes **Flipkart** listings.
- **Custom Email Domains:** Customize the email domains to be included in the search (default is @gmail.com).
- **Proxy Support:** Use proxies to avoid rate-limiting issues and scrape seamlessly.

---

### 📚 Input Parameters

```
{
  "keywords": ["john", "marketing"],
  "location": "New York",
  "platform": "Flipkart",
  "customDomains": ["@gmail.com"],
  "proxyConfiguration": {
    "useApifyProxy": true
  }
}
```

The **Flipkart Email Scraper** uses the following input parameters for customization:

- **keywords:**

- A list of keywords to search for (e.g., `["john", "marketing"]`).
- **location:**

- Filter search results by location (optional).
- **platform:**

- Scrapes from **Flipkart** (this is the only available option).
- **customDomains:**

- A list of custom email domains to filter the results (e.g., `@gmail.com`).
- **proxyConfiguration:**

- Optional setting for configuring proxy usage.

---

### 📈 Output Structure

The output data is structured as follows:

- **keyword:** The search keyword used.
- **title:** The name of the product or listing associated with the email address.
- **description:** A description containing the extracted email address.
- **url:** The link to the Flipkart page where the email was found.
- **email:** The extracted email address.

#### Example Output JSON

```
[
  {
    "keyword": "john",
    "title": "John's Marketing Gadget",
    "description": "Contact us at johnmarketing@gmail.com",
    "url": "https://www.flipkart.com/johns-marketing-gadget/p/itm12345678",
    "email": "johnmarketing@gmail.com"
  }
]
```

---

### 🛠️ How to Use

1. **Input Keywords and Email Domains:**

- Enter the desired keywords (e.g., `["john", "marketing"]`) and custom email domains.
2. **Run the Actor:**

- Click on **Run** to start the email scraping process from **Flipkart**.
3. **Enable Proxies (Optional):**

- If you need to scrape at a high volume, set up proxies to avoid rate-limiting issues.
4. **Download & Use the Data:**

- After scraping, you can download the results in formats like **JSON**, **CSV**, or **Excel** for outreach, marketing, or further analysis.

---

### 👩‍🎓 Best Use Cases

- **Lead Generation:** Build a list of **Flipkart emails** for marketing and outreach.
- **Product Marketing:** Identify key contacts for product promotions or partnerships on Flipkart.
- **Market Research:** Gather contact details of product vendors and businesses in the Flipkart marketplace.
- **Data Aggregation:** Integrate **Flipkart email** data into your CRM or email marketing tool.

---

### 💬 Support & Feedback

Need help with the **Flipkart Email Scraper** or have feedback to improve it? We would love to hear from you! Contact us through our support channels for any questions or suggestions.

---