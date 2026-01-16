# 🕷️ Basic Web Crawler

Basic Web Crawler is a Python-based CLI tool that crawls a website
and discovers all reachable pages within the same domain.

It is designed for learning how web crawling works
while keeping scope limited and controlled.

---

## Overview

Web crawling is the foundation of many security and recon tools.
Understanding how pages connect to each other
helps in mapping attack surface and application structure.

This crawler:
- Starts from a single URL
- Follows internal links only
- Avoids revisiting the same page
- Builds a simple map of discovered pages

---

## Features

- Crawls pages within the same domain only
- Recursively follows internal links
- Prevents duplicate visits
- Prints visited pages in real time
- Supports optional output saving to a file
- Simple and readable codebase

---

## How It Works

The crawler extracts the base domain from the target URL.

For each page:
- The HTML content is fetched
- All anchor links are extracted
- Only links belonging to the same domain are followed
- Each new page is visited recursively

Visited URLs are tracked to prevent infinite loops.

---

## Usage

Run the crawler like this  
python crawler.py -u <url>

To save the discovered pages to a file  
python crawler.py -u <url> -o output.txt

The crawler will print each visited page
and show the total count at the end.

---

## Output

The tool displays:
- Each page as it is visited
- Total number of unique pages discovered

If output saving is enabled,
all discovered URLs are written to the specified file.

---

## Requirements

- Python 3.x
- requests library
- beautifulsoup4 library

Install dependencies if needed  
pip install requests beautifulsoup4

---

## Notes

- Crawling is limited to the same domain
- Does not handle JavaScript-rendered links
- No rate limiting or depth control
- Intended for learning and authorized use only

---

## Final Thoughts

Crawling teaches you how applications are structured.
If you understand crawling,
you understand where to look next.
