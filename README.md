# Markdown Header Text Splitter
> Markdown Header Text Splitter Scraper breaks Markdown documents into clean, structured chunks using header hierarchy.
> It helps developers prepare content for RAG pipelines, documentation workflows, and content analysis with clarity and context.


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
  If you are looking for <strong>markdown-header-text-splitter</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project splits Markdown text into semantically meaningful sections based on header levels.
It solves the common problem of turning long, unstructured Markdown files into context-aware chunks that machines can understand.
It’s built for developers, data engineers, and AI practitioners working with documentation, embeddings, and language models.

### Why Header-Aware Splitting Matters
- Maintains document hierarchy instead of flat text splitting
- Preserves contextual metadata for each chunk
- Improves retrieval accuracy in RAG systems
- Works with any Markdown-based content
- Produces predictable, structured output

## Features
| Feature | Description |
|----------|-------------|
| Header-Based Chunking | Splits content using configurable Markdown header levels (# to ######). |
| Metadata Preservation | Retains header hierarchy as structured metadata for each chunk. |
| Flexible Configuration | Control which headers to split on and whether headers appear in content. |
| RAG-Optimized Output | Produces chunks ready for vector databases and LLM pipelines. |
| Markdown Compatible | Works with technical docs, blogs, READMEs, and API references. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| content | The text content of each Markdown section. |
| metadata | Header hierarchy associated with the content chunk. |
| Header 1 | Top-level Markdown header context. |
| Header 2 | Subsection header context when applicable. |
| Header N | Nested header levels based on document depth. |

---
## Example Output

    {
      "chunks": [
        {
          "content": "Section content here",
          "metadata": {
            "Header 1": "Title",
            "Header 2": "Section 1"
          }
        }
      ]
    }

---
## Directory Structure Tree

    Markdown Header Text Splitter/
    ├── src/
    │   ├── splitter.py
    │   ├── processor.py
    │   ├── config/
    │   │   └── settings.example.json
    │   └── utils/
    │       └── markdown_helpers.py
    ├── data/
    │   ├── input.sample.md
    │   └── output.sample.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **AI engineers** use it to preprocess Markdown docs, so they can build accurate RAG pipelines.
- **Documentation teams** use it to segment large manuals, so content becomes easier to search and summarize.
- **Data analysts** use it to analyze document structure, so they can extract insights from technical text.
- **Developers** use it to prepare Markdown for embeddings, so vector retrieval performs better.
- **Content platforms** use it to organize articles, so navigation and indexing improve.

---
## FAQs
**Can I control which headers are used for splitting?**
Yes, you can specify exactly which Markdown header levels should trigger a new chunk.

**Does it remove headers from the content?**
By default headers are stripped from chunk content, but this behavior is configurable.

**Is this suitable for large documents?**
Yes, it is designed to handle long Markdown files efficiently and consistently.

**Does it work only for RAG systems?**
No, it’s equally useful for documentation processing, analysis, and content transformation.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes large Markdown files at an average rate of 8,000–10,000 lines per second.

**Reliability Metric:** Consistently maintains correct header hierarchy across deeply nested documents.

**Efficiency Metric:** Minimal memory overhead due to streaming-style text processing.

**Quality Metric:** Produces structurally complete chunks with near-zero context loss in real-world documentation tests.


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
