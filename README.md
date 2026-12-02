# 🏠 UK Real Estate Scraper (Technical Challenge)

![License](https://img.shields.io/badge/License-MIT-green)
![Repo Size](https://img.shields.io/github/repo-size/reory/UK-Real-Estate-Scraper?cacheSeconds=60)
![Last Commit](https://img.shields.io/github/last-commit/reory/UK-Real-Estate-Scraper?cacheSeconds=60)

<p align="center">

  <!-- Core Language -->
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />

  <!-- Web Scraping & Automation -->
  <img src="https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white" />
  <img src="https://img.shields.io/badge/BeautifulSoup-4B8BBE?style=for-the-badge&logo=python&logoColor=white" />

</p>

A proof-of-concept web automation project built to explore data extraction from modern JavaScript-rendered websites using Selenium and browser automation.

---

## 📑 Table of Contents

### Project Overview
- [Why This Project Exists](#-why-this-project-exists)
- [Detailed Tech Stack Logic](#️-detailed-tech-stack-logic)

### Setup & Usage
- [Prerequisites](#️-prerequisites)
- [How To Run The Project](#-how-to-run)

### Project Notes
- [Ethical Note](#️-ethical-note)
- [Key Learnings](#-key-learnings)
- [Data Output](#-data-output)
- [Property Price Summary](#-property-price-summary)

### Community & Future Work
- [Contributions](#-contributing)
- [Roadmap Features](#️-roadmap-features)

---

## 🧠 Why This Project Exists

Modern websites increasingly rely on JavaScript-based
interfaces that cannot be accessed through traditional
HTML scraping alone.

This project was created as a learning exercise to
understand browser automation, dynamic content rendering,
and responsible data extraction techniques using Python.

---

## 🛡️ Ethical Note

This project was developed as a proof of concept and educational exercise.

Only a limited number of pages were accessed, and extensive crawling was intentionally avoided to respect server resources and website terms of service.

The project exists to demonstrate browser automation, dynamic content handling, and responsible web data extraction techniques.

---

## 🛠️ Detailed Tech Stack Logic

* **Selenium & WebDriver-Manager**: Leveraged for browser automation to handle dynamic DOM updates and JavaScript execution.
* **BeautifulSoup4 (lxml)**: Utilized for high-speed parsing of rendered HTML strings.
* **Pydantic Models**: (Planned) For strict data typing and validation of scraped property objects.

---

<details>
  <summary>🚀 The Journey: Overcoming Technical Hurdles</summary>
  
This project was significantly more challenging than any other standard scraping tasks due to the target's security layers. It was rewarding to finally get some data.

### The Scrapy vs. JS Wall
Initially attempted using **Scrapy**, which failed to capture data because the property listings were injected via Asynchronous JavaScript. The site returned a 200 OK but with a nearly empty HTML body (4KB).

### Selenium Pivot
Switched to **Selenium** to simulate a real user environment. 
* **Custom Binary Pathing:** Configured the script to point directly to the Chrome binary to resolve environment-specific conflicts.
* **Stealth Configuration:** Implemented `AutomationControlled` flags and custom User-Agents to reduce the bot fingerprint.

### Handling Dynamic Content
* **Explicit Waits:** Used `WebDriverWait` to ensure elements were present before extraction.
* **Scroll-to-View:** Implemented a JavaScript scroll trigger to bypass "lazy-loading" mechanisms that hide property data until user interaction is detected.

### Bypassing Interstitials
Investigated cookie consent banners and verified that property data could still be extracted from the rendered DOM without requiring manual user interaction.

</details>

---

## 📊 Data Output

The scraper successfully extracted property titles and pricing into a structured CSV format: Below is one of them.

| Property ID | Location or Title | Price |
| :--- | :--- | ---: |
| Property 01 | Fenton Place, Middleton, LS10 4FH | £135,000 |
| Property 02 | Claremont Terrace, Leeds, LS12 3EB | £140,000 |
| Property 03 | The Oval, Leeds, LS14 6AZ | £230,000 |
| Property 04 | Prospect Terrace, Farsley, LS28 5ES | £200,000 |
| Property 05 | Rochester Wynd, Leeds, LS17 8XU | £560,000 |
| Property 06 | Kirkwood Close, Leeds, LS16 7EW | £250,000 |
| Property 07 | Sandmoor Lane, Leeds, LS17 7EA | £1,800,000 |
| Property 08 | Foundry Mill Gardens, Leeds, LS14 6RG | £250,000 |
| Property 09 | Lanshaw Crescent, Leeds, LS10 3NN | £230,000 |
| Property 10 | Heath Grove, Pudsey, LS28 8HP | £255,000 |

---

## 🏠 Property Price Summary

The scraper also generates a high-level summary of the collected property data:

| Metric | Value |
|---------|---------:|
| Properties Collected | 30 |
| Total Property Value | £6,843,000 |
| Average Price | £228,100 |
| Highest Price | £475,000 |
| Lowest Price | £30,000 |

This summary is displayed in the terminal after each scrape and provides a quick overview of the local property market without requiring manual analysis of the CSV output.

---

## ⚙️ Prerequisites

Before running the scraper, ensure you have the following installed:

1. **Google Chrome**: This scraper uses the Chrome browser to render JavaScript. [Download Google Chrome here](https://www.google.com/chrome/).
2. **Python 3.12+**: Developed and tested on Python 3.12
3. **Chrome Driver**: Automatically managed via `webdriver-manager`, but requires Chrome to be installed in the default system path.
4. **uv**: Required for dependency and environment management.

---

## 🚀 How to Run

### Clone the repository
```bash
git clone https://github.com/reory/real_estate_web_scraper.git
cd real_estate_web_scraper
```

### Set Up a Virtual Environment
```bash
# Create the virtual environment
uv venv .venv
```

#### Linux / Debian / Ubuntu
```bash
source .venv/bin/activate
```

#### macOS
```bash
source .venv/bin/activate
```

### Install dependences
```bash
uv sync
```

### Configuration

- Open property_scraper.py and ensure the chrome_options.binary_location points 
to your chrome.exe

### Execute the scraper

```bash
uv run python property_scraper.py
```

---

<details>
  <summary>📢 Potential Improvements</summary>

Since this project was a Proof of Concept (PoC), there are several areas for growth:
* **Multi-Page Collection**: Implemented via URL-based pagination to aggregate listings from multiple result pages.
* **Data Cleaning**: Implementing Pydantic models to cast prices as integers and validate addresses.
* **Headless Mode**: Optimizing the Selenium configuration to run without a visible browser window.
* **Proxy Integration**: Adding rotating proxies to further reduce the risk of IP rate-limiting.
* **Integration**: Adding Playwright - behaves like a real user and can scrape more
effectively.

</details>

---

<details>
  <summary>💖 Acknowledgments</summary>

* **Future Contributors**: A huge thank you in advance to anyone who forks this repo. Your insights help turn small scripts into robust tools.
* **The Real Estate Tech Community**: Gratitude for the documentation and forums that help navigate the complex landscape of property data.
* **Open Source Community**: For providing powerful tools like Selenium and BeautifulSoup that make "cracking" these challenges possible.

</details>

---

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

If you have a suggestion that would make this better, please fork the repo and create a pull request. You can also simply open an issue with the tag "enhancement".

1. **Fork the Project**
2. **Create your Feature Branch** (`git checkout -b feature/AmazingFeature`)
3. **Commit your Changes** (`git commit -m 'Add some AmazingFeature'`)
4. **Push to the Branch** (`git push origin feature/AmazingFeature`)
5. **Open a Pull Request**

---

## 🛣️ Roadmap Features

- [x] Multi-Page Collection: Extend the scraper beyond the first results page by iterating through URL-based pagination (?page=2, ?page=3) and aggregating listings into a single CSV report while avoiding duplicates.
- [x] Property Price Summary:
Display total, average, minimum, and maximum property prices after each scrape.
- [ ] Expand AREA_MARKERS to support broader West Yorkshire market analysis including Bradford, Halifax, Castleford, Wakefield, Dewsbury, Batley and surrounding areas.
- [ ] Property Analytics Dashboard:
Generate charts and visual summaries from collected property data using Dash.
- [ ] Data Validation with Pydantic:
Validate property prices, addresses, and listing details before exporting data.
- [ ] Historical Price Tracking:
Store property listings over time to monitor price changes and local housing market trends.
- [ ] CSV & Excel Export Support:
Provide additional export formats for downstream analysis and reporting workflows.
- [ ] Geographic Property Mapping:
Visualize extracted properties on interactive maps to explore regional housing patterns and pricing clusters.

---

**Built By Roy Peters** [Click here for contact details 😁](https://www.linkedin.com/in/roy-p-74980b382/)
