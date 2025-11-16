# Research Article Data Pipeline - Summary

**Problem Analysis:**  
- Semantic Scholar API for structured metadata and open-access PDFs; Google Scholar scraping via Playwright/Selenium for supplementary data.  
- Ethical considerations: respect API limits, terms of service, and use only for research/education.  

**Workflow:**  
1. User provides research topic.  
2. Fetch metadata/PDFs (Semantic Scholar) and scrape Google Scholar for additional metadata.  
3. Clean, deduplicate, and validate data; extract PDF text with PyMuPDF.  
4. Insert processed records into Supabase `articles` table with relevant fields.  

**Reflection & Insights:**  
- APIs are reliable and ethical; browser automation helps non-API sources.  
- Logging, validation, and handling download failures are critical for reproducibility.  
- Playwright/Selenium simulates browser activity to avoid blocking; Supabase ensures secure, scalable storage.
