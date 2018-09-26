In addition to the examples listed below, [the tests](https://github.com/alexleen/scrape-x/tree/master/Source/ScrapeX.Test) are always a good place to look for usage and expected behavior.

### Table of Contents:
[Scrape Single Target Page](#scrape-single-target-page)
[Scrape Several Target Pages](#scrape-several-target-pages)
[Scrape Multiple Target Pages from Search Result](#scrape-several-target-pages)
[Scrape Multiple Target Pages from Search Result with Predicate](#scrape-several-target-pages)
[Scrape Several Target Pages](#scrape-several-target-pages)
[Scrape Several Target Pages](#scrape-several-target-pages)
# Scrape Single Target Page
```cs
private static void Main(string[] args)
{
    IScraperFactory scraperFactory = new ScraperFactory();

    //Set up a new scraper to scrape a single page
    IScraper scraper = scraperFactory.CreateSinglePageScraper("https://austin.craigslist.org/apa/d/path-to-listing/123456789.html");

    //Sets XPaths used for retrieving data from the target page.
    //Keys are used to identify the data in the callback to the Go method.
    scraper.SetTargetPageXPaths(new Dictionary<string, string>
            {
                { "latitude", "//*[@id=\"map\"]/@data-latitude" },
                { "longitude", "//*[@id=\"map\"]/@data-longitude" },
                { "price", "/html/body/section/section/h2/span[2]/span[1]" },
                { "br", "/html/body/section/section/section/div[1]/p[1]/span[1]/b[1]" },
                { "sqft", "/html/body/section/section/section/div[1]/p[1]/span[2]/b" }
            })
            //Go!
            //Everytime a target page is scraped this callback is called.
            .Go(OnResultRetrieved);
}

private static void OnResultRetrieved(string link, IDictionary<string, string> results)
{
    //Do something with the results...
    Console.WriteLine(results["br"]);
}
```
# Scrape Several Target Pages
# Scrape Multiple Target Pages from Search Result
# Scrape Multiple Target Pages from Search Result with Predicate
The following example scrapes multiple search results but won't visit the result link unless a specified predicate is successfully met. This can reduce scrape time and bandwidth.
```cs
private static void Main(string[] args)
{
    IScraperFactory scraperFactory = new ScraperFactory();

    //Set up a new scraper to scrape Austin's craigslist
    IPaginatingScraper scraper = scraperFactory.CreatePaginatingScraper("https://austin.craigslist.org");

    //Set the URL for the results page. In this case, "apts/housing for rent".
    scraper.SetResultsStartPage("/search/apa")
           //Set the XPath for search result nodes
           .SetIndividualResultNodeXPath("//*[@id=\"sortable-results\"]/ul/li")
           //Sets the XPath for search result links relative to result node
           .SetIndividualResultLinkXPath("a/@href")
           //Sets a predicate that decides whether or not an individual result should be visited or not.
           //In this case, results are only visited if their "housing" span contains "1br".
           //This saves considerable bandwidth.
           .SetResultVisitPredicate(housing => housing.Contains("1br"), "p/span[2]/span[2]")
           //Sets "Next" button link XPath
           .SetNextLinkXPath("//*[@id=\"searchform\"]/div[3]/div[3]/span[2]/a[3]/@href")
           //Sets XPaths used for retrieving data from the target page.
           //Keys are used to identify the data in the callback to the Go method.
           .SetTargetPageXPaths(new Dictionary<string, string>
           {
               { "latitude", "//*[@id=\"map\"]/@data-latitude" },
               { "longitude", "//*[@id=\"map\"]/@data-longitude" },
               { "price", "/html/body/section/section/h2/span[2]/span[1]" },
               { "br", "/html/body/section/section/section/div[1]/p[1]/span[1]/b[1]" },
               { "sqft", "/html/body/section/section/section/div[1]/p[1]/span[2]/b" }
           })
           //Go!
           //Everytime a target page is scraped this callback is called.
           .Go(OnResultRetrieved);
}

private static void OnResultRetrieved(string link, IDictionary<string, string> results)
{
    //Do something with the results...
    Console.WriteLine(results["br"]);
}
```
# Scrape Multiple Target Pages from Search Result with Throttling
ScrapeX can wait a specified amount of time before visiting each result or target page. This can save considerable bandwidth.
# Use Your Own HttpClient
It's often the case that you'll need authentication, cookies, headers, etc. to scrape your data. This can be achieved using an HttpClient to send and receive the web requests.