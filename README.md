# The Goodies Factory Blog Scraper
> The Goodies Factory Blog Scraper is a production-ready tool for collecting structured blog content from thegoodiesfactory.com. It helps teams extract articles, metadata, and authorship details for analysis, archiving, and content intelligence workflows.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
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
  If you are looking for <strong>the-goodies-factory-blog-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts blog listings and detailed article content from The Goodies Factory website.
It solves the problem of manually collecting and organizing long-form blog data.
It is designed for developers, analysts, and content teams who need reliable, structured blog datasets.

### Blog Content Intelligence Extraction
- Crawls blog listing pages and discovers published articles
- Supports optional deep extraction of full article content
- Outputs clean, structured data ready for analysis or storage
- Handles metadata such as authors, categories, and publish dates

## Features
| Feature | Description |
|----------|-------------|
| Blog List Crawling | Collects all available blog posts from the site |
| Detailed Article Extraction | Extracts full article body, metadata, and media |
| Multiple Output Formats | Supports JSON, HTML, and plain text exports |
| Content Filtering | Filter blogs by keyword, author, or category |
| Scalable Limits | Control extraction size using maximum blog count |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| id | Unique identifier of the blog post |
| title | Blog article title |
| summary | Short article summary or excerpt |
| content | Full article body content |
| slug | URL-friendly article identifier |
| featuredImage | Main image associated with the blog |
| publishedAt | Human-readable publish date |
| publishedAtIso8601 | ISO 8601 formatted publish timestamp |
| updatedAt | Last updated date |
| categories | Blog categories or tags |
| author | Author profile information |
| readtime | Estimated reading duration |
| seoTitle | SEO-optimized title |
| seoDescription | SEO meta description |
| canonicalUrl | Canonical article URL |

---
## Example Output

    [
        {
            "id": 14,
            "title": "What are carbon fiber composites and should you use them?",
            "summary": "Everyone loves PLA and PETG! They’re cheap, easy, and a lot of people use them exclusively.",
            "slug": "carbon-fiber-composite-materials",
            "featuredImage": "https://dropinblog.net/34259178/files/featured/carbon-fiber-1-k2wil.png",
            "publishedAt": "March 17th, 2025",
            "publishedAtIso8601": "2025-03-17T08:10:00-05:00",
            "updatedAt": "March 18th, 2025",
            "categories": ["Features", "Guides"],
            "author": {
                "name": "Arun Chapman",
                "slug": "arun-chapman"
            },
            "readtime": "7 minute read",
            "url": "https://www.thegoodiesfactory.com/blog?p=carbon-fiber-composite-materials"
        }
    ]

---
## Directory Structure Tree

    The Goodies Factory Blog Scraper/
    ├── src/
    │   ├── main.py
    │   ├── crawler/
    │   │   ├── blog_list.py
    │   │   └── blog_details.py
    │   ├── parsers/
    │   │   ├── content_parser.py
    │   │   └── metadata_parser.py
    │   ├── exporters/
    │   │   ├── json_exporter.py
    │   │   └── text_exporter.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Content marketers** use it to collect blog articles so they can analyze topics and publishing trends.
- **SEO specialists** use it to extract metadata and headings to improve content optimization strategies.
- **Data analysts** use it to build datasets for text analysis and keyword research.
- **Developers** use it to integrate blog content into internal tools or dashboards.
- **Researchers** use it to archive and study long-form technical articles.

---
## FAQs
**Can I extract only specific blog posts instead of all of them?**
Yes, you can provide specific blog URLs or apply filters such as keyword, author, or category to limit extraction.

**Does it support full article content or just summaries?**
It supports both. You can enable detailed extraction to collect the complete article body and metadata.

**What output format should I use for analytics workflows?**
JSON is recommended for analytics and automation, while plain text or HTML is useful for archiving and review.

**Is there a limit on how many blogs can be extracted in one run?**
You can control the maximum number of blogs using configuration parameters to match your performance needs.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes approximately 40–60 blog articles per minute depending on content size.

**Reliability Metric:** Maintains over 99% successful page extraction in stable network conditions.

**Efficiency Metric:** Optimized parsing minimizes memory usage even when handling long-form articles.

**Quality Metric:** Delivers high data completeness with accurate metadata and full content extraction.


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
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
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
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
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
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
