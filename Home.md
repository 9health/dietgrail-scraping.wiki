Welcome to the dietgrail-scraping wiki!

# Introduction

The original way to use ```C#``` in Microsoft Visual Studio is not worked to scrape website [DietGrail GI and GL of Foods](http://dietgrail.com/gid/) website.

It needs to try another way to create it.

# Methodology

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