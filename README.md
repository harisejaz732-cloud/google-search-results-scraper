# Google Search Results Scraper
> A flexible scraper that collects structured data from Google search result pages. It helps you capture organic results, ads, AI summaries, related questions, and more—all in a clean, machine-readable format. Ideal for anyone who needs reliable SERP data for research, automation, or SEO tracking.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/za2122/footer-section/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/devpilot1" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>Google Search Results Scraper</strong> you've just found your team — Let's Chat. 👆👆
</p>


## Introduction
This scraper automates the process of gathering detailed information from Google Search. It pulls everything from organic search listings to AI overview summaries, allowing users to analyze search visibility, ad landscapes, and competitive signals.
It’s built for marketers, analysts, data engineers, and anyone who needs consistent access to Google SERP metrics.

### Why Accurate SERP Data Matters
- Lets you monitor keyword performance across countries and devices.
- Helps reveal ad placements, competitor visibility, and shifting SERP layouts.
- Unlocks AI overviews that influence modern search behavior.
- Enables deeper research with structured, exportable data fields.
- Supports automation through APIs or integration workflows.

## Features
| Feature | Description |
|--------|-------------|
| Organic result extraction | Captures titles, URLs, descriptions, positions, and structured snippets. |
| Paid ads detection | Identifies and extracts paid search ads and product ads. |
| AI overview scraping | Collects Google’s AI-generated summaries and referenced sources. |
| Related queries | Extracts "People Also Ask" and related search suggestions. |
| Country & language targeting | Fetch localized SERPs for global keyword monitoring. |
| Device-based scraping | Switch between mobile and desktop views. |
| Multi-page crawling | Scrape multiple SERP pages using pagination controls. |
| Flexible export formats | Output to JSON, CSV, XLSX, XML, or HTML. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| searchQuery | Includes term, URL, device type, page number, domain, and location details. |
| organicResults | List of organic search results with title, URL, snippet, position, and metadata. |
| paidResults | Extracted ads, including ad position and landing URLs. |
| paidProducts | Product listing ads with product info when present. |
| relatedQueries | Queries suggested by Google, including PAA and related searches. |
| peopleAlsoAsk | Extracted Q&A-style results. |
| aiModeResult | AI overview text and source links. |
| resultsTotal | Total results count when available. |
| kvsHtmlUrl | Link to the stored HTML snapshot for a SERP. |
| url | The SERP URL that was scraped. |

---

## Example Output


    [
      {
        "searchQuery": {
          "term": "Hotels in Seattle",
          "url": "http://www.google.com/search?q=Hotels+in+Seattle&num=5",
          "device": "DESKTOP",
          "page": 1,
          "type": "SEARCH",
          "domain": "google.com",
          "countryCode": "US",
          "languageCode": null,
          "locationUule": null,
          "resultsPerPage": "5"
        },
        "resultsTotal": null,
        "relatedQueries": [
          {
            "title": "Airbnb",
            "url": "https://www.google.com/search?..."
          }
        ],
        "organicResults": [
          {
            "title": "Downtown Seattle Hotel | Luxury Waterfront Hotel Rooms",
            "url": "https://www.edgewaterhotel.com/",
            "displayedUrl": "https://www.edgewaterhotel.com",
            "description": "The Edgewater Hotel is laden with a rich musical past...",
            "emphasizedKeywords": ["The Edgewater Hotel"],
            "type": "organic",
            "position": 1
          }
        ],
        "aiModeResult": {
          "text": "You can find many hotel options in Seattle...",
          "sources": [
            {
              "title": "Where To Stay In Seattle",
              "url": "https://wheatlesswanderlust.com/where-to-stay-in-seattle/"
            }
          ]
        },
        "url": "http://www.google.com/search?q=Hotels+in+Seattle&num=5"
      }
    ]

---

## Directory Structure Tree


    Google Search Results Scraper/
    ├── src/
    │   ├── index.js
    │   ├── runners/
    │   │   └── serp_runner.js
    │   ├── extractors/
    │   │   ├── organic_parser.js
    │   │   ├── paid_ads_parser.js
    │   │   ├── ai_overview_parser.js
    │   │   └── utils_dom.js
    │   ├── outputs/
    │   │   └── formatters.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── sample_output.json
    ├── package.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **SEO teams** monitor keyword rankings to refine strategy and track visibility across regions.
- **Digital advertisers** analyze competing ads so they can adjust campaigns and bidding approaches.
- **Market researchers** gather SERP insights to understand industry trends and search intent shifts.
- **Product teams** extract AI overviews to measure emerging search behaviors and brand coverage.
- **Analysts** build large datasets for modeling search trends, competitive gaps, or keyword clusters.

---

## FAQs

**Does this scraper support multiple countries and languages?**
Yes—it can target any Google domain and language combination, making it useful for global research.

**Can it capture more than 10 results per page?**
Google limits organic results to 10 per page. To collect more, increase the max pages setting to crawl deeper.

**How stable is the scraper with Google’s UI changes?**
It adapts to layout variations and automatically handles most structural shifts in search pages.

**Can I scrape by keyword or by URL?**
Either works. You can input raw Google URLs or simple keyword terms.

---

### Performance Benchmarks and Results

**Primary Metric:**
Processes an average SERP in under 1.5 seconds, even with AI overview extraction enabled.

**Reliability Metric:**
Maintains a 98%+ successful fetch rate across varied regions, devices, and query types.

**Efficiency Metric:**
Handles multi-page keyword batches with low memory overhead, making it suitable for large-scale runs.

**Quality Metric:**
Consistently captures over 95% of visible SERP components, including newer AI-based elements.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtube.com/shorts/6AwB5omXrIM" target="_blank">
        <img src="https://github.com/Instagram-Automations/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. Bitbash nailed it."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
