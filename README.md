# CS4250-Final-Project

## Overview
This project is a mini search engine that crawls CPP's Civil Engineering faculty research and content, and provides a CLI tool for searching professors based on text queries. The system will crawl starting from the base home page https://www.cpp.edu/engineering/ce/index.shtml, and then it will extract each faculty member's searchable content. The content is then processed and stored on MongoDB, where it will be indexed for retrieval. A query interface will then rank faculty pages by relevance, and it will return a link, faculty name, and text snippet for each result

Usage:
```bash
    python ce_search_engine.py crawl     # crawl + store pages, build documents + inverted_index
    python ce_search_engine.py search    # interactive search (5 results per page)
```
Requires: ```pip install requests beautifulsoup4 pymongo```

MongoDB is also required for the program to access and store the crawled data.
```bash
brew tap mongodb/brew
brew install mongodb-community
brew services start mongodb-community
```

## Tech Stack
- Python
- Requests
- BeautifulSoup
- PyMongo
