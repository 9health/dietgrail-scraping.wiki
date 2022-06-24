Welcome to the dietgrail-scraping wiki!

# Introduction

The original way to use ```C#``` in Microsoft Visual Studio is not worked to scrape website [DietGrail GI and GL of Foods](http://dietgrail.com/gid/) website.

It needs to try another way to create it.

# Methodology

## Libraries

```mermaid
flowchart LR
    A[1. Requests] --> B[2. Scrapy] --> C[3. Cheerio.js] --> D[4. Selenium]
```

Firstly, Python ```requests```library is used to crawl the web page but is is succesful only for first web page.

The website server back-end used ```ASP.NET``` language so ```__EVENTTARGET```, ```__EVENTARGUMENT```, ```__LASTFOCUS``` post data is used but the second table in that web page can't be get!

```mermaid
flowchart LR
    A[Get Page 1] --> OK

    B[Get Page 2] --> NG

    C[Get Page 3] --> NG
```

Secondly, another method was found in the Internet by using ```Scrapy```. It is more powerful than ```requests``` Python lib. However, it seemed complicated by using Python class it was not used.

The third method is using ```Cheerio.js``` and ```request-promise``` libraries in node.js to download and parse data from website.It could be better to use ```Puppeteer``` library to control Chromium headless browser which have full JavaScript engine to parse website. However, ```JavaScript``` is not familiar with us so it was not used.

Because Python is more popular and the ```Selenium``` library could be used to remotely control **Firefox** browser with a full ```JavaScript``` engine. It is absolutely known that the second table in that web page could be parsed with Python ```Beautiful Soup``` library!

```mermaid
flowchart LR
    A[Get Page 1] -- wait for 5 seconds -->  B[Get Page 2] --  wait for 5 seconds --> C[Get Page 3]
```

It should have a delay between 2 web pages to wait for the browser to load the website.

## Output data

```mermaid
flowchart LR
    A[Download web pages] --> B[Process data] --> C[Save to csv files]
```

Contents from ```html``` pages were processed by Python Beautiful Soup library and saved to a ```csv``` file using Pandas library.

## Offline Processing

```mermaid
flowchart LR
    A[Download web pages starting from any table] --> D[Save to html files] --> B[Process data] --> C[Save to csv files]
```

Because there are hundred of pages need to be downloaded and the server returns ```Server Error in / Application.``` after about 50 to 100 pages, it needs to find a way to solve this.

Firstly, automatically downloading from any table is supported. The Python script will automatically calculate which number to be clicked such as `21`, `41`, ...

Secondly, to save the server bandwidth, web pages will be saved offline and processed later. There is an option to process web pages only without download!!!

With offline pages, they could be used to verify the downloaded content.

To save the webpage, ```PyAutoGui``` library is used since the ```Ctrl + S``` shortcut key can't be used in ```Selenium```

In addition, another delay was added between each 50 web pages downloading.

## Parameter file

To make the Python script easier to use. A parameter file shoud be used.

The content of parameter file ```setting_scrape.txt``` is

```
# Set timeout for webpage
WEBPAGE_TIMEOUT    = 15
WEBPAGE_LOAD       = 2.7

# Set number of pages to pause (page unit) and pause time (second unit)
WEBPAGE_PAUSE      = 10
WEBPAGE_PAUSE_TIME = 90

# Set chart scraping option
# 0: OFF, 1: ON
WEBPAGE_CHART_ON   = 0

# Process offline webpages
# 0: OFF, 1: ON
WEBPAGE_OFFLINE_PARSE = 0

# Last page is 219
GI_START_PAGE   =   1
GI_STOP_PAGE    =   4
GI_LAST_PAGE    = 219

GI_ROW_NUM      = 14
GI_COL_NUM      = 4

GI_ROW_NUM_LAST = 3
```

# Flow

```mermaid
flowchart TD
    S1((START)) --> A[Parsing parameter file]
    A  --> B1{Check OFFLINE web pages setting?}
    B1 --> |Yes| C1[Remove offline html folders]
    C1 --> C2{START page > 1}
    C2 --> |Yes| D1[Click ... to go to START page]
    D1 --> E1[LOOP through START page to STOP page]
    C2 --> |No| E1
    E1 --> E2[Check LAST page] --> E3[Check CHART ENABLE setting] --> E4[DELAY between each web pages] --> E5[DELAY between each 50 web pages]
    E5 --> E6[SAVE web pages] --> F1[OFFLINE processing]
    B1 --> |No| F1
    F1 --> F2[LOOP through START page to STOP page]
    F2 --> F3[Check LAST page] --> F4[Check CHART ENABLE setting] --> F5[Parsing data]
    F5 --> G1[Save to csv file]
    G1 --> Z1((END))
```

Here is the full flow of Python script file. It assists to explain flow that used in the Python script.

# Limitations

- Food category is not crawled
- Protein, carb, fab percentage numbers in chart image are not text
- The mechanism to resume after server is error is not automatic. It could be better by checking the last good web pages and run by checking from ```csv``` or a database!!!

# Notes

- Until 2022/Jun/23, Mermaid is not supported in GitHub Wiki.

# References
- [Creating diagrams](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)
- [How do I clone a GitHub wiki?](https://gist.github.com/subfuzion/0d3f19c4f780a7d75ba2)
- [Adding or editing wiki pages](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages)
- [How to access Github Wiki Branches](https://stackoverflow.com/questions/32049506/how-to-access-github-wiki-branches)
- [Mermaid integration in Wiki pages #11612](https://github.com/orgs/github-community/discussions/11612)
- [GitHub Keyboard shortcuts](https://docs.github.com/en/get-started/using-github/keyboard-shortcuts)
- [Flowcharts - Basic Syntax](https://mermaid-js.github.io/mermaid/#/flowchart)