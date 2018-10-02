In addition to the examples listed below, [the tests](https://github.com/alexleen/scrape-x/tree/master/Source/ScrapeX.Test) are always a good place to look for usage and expected behavior.

### Table of Contents:
* [Scrape Single Target Page](#scrape-single-target-page)
* [Scrape Several Target Pages](#scrape-several-target-pages)
* [Scrape Multiple Target Pages from Search Result](#scrape-multiple-target-pages-from-search-result)
  * [with Predicate](#with-predicate)
  * [with Throttling](#with-throttling)
* [Scrape Result Page Itself](#scrape-result-page-itself)
* [Use Your Own HttpClient](#use-your-own-httpclient)
  * [Simple Authentication Example](#simple-authentication-example)
    * [Using a Header](#using-a-header)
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
The above example can simply be put in a loop to scrape multiple target pages.
```cs
private static void Main(string[] args)
{
    IScraperFactory scraperFactory = new ScraperFactory();

    string[] urls = new[]
    {
        "https://austin.craigslist.org/apa/d/path-to-listing/123456789.html",
        "https://austin.craigslist.org/apa/d/path-to-another-listing/123456789.html"
    };

    foreach (string url in urls)
    {
        //Set up a new scraper to scrape a single page
        IScraper scraper = scraperFactory.CreateSinglePageScraper(url);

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
}

private static void OnResultRetrieved(string link, IDictionary<string, string> results)
{
    //Do something with the results...
    Console.WriteLine(results["br"]);
}
```
# Scrape Multiple Target Pages from Search Result
It's often the case that you'll want to scrape a bunch of search results. Use `CreatePaginatingScraper(string)` to create a scraper that iterates through pages of search results, visits each one, and scrapes data from the page.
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
## with Predicate
Add a call to `SetResultVisitPredicate(...)` so that the scraper won't visit the result link unless the specified predicate is successfully met. This can reduce scrape time and bandwidth.
```cs
//Sets a predicate that decides whether or not an individual result should be visited or not.
//In this case, results are only visited if their "housing" span contains "1br".
//This saves considerable bandwidth.
.SetResultVisitPredicate(housing => housing.Contains("1br"), "p/span[2]/span[2]")
```
## with Throttling
Add a call to `ThrottleTargetResultRetrieval(TimeSpan)` to specify how much time the scraper waits before scraping a search result. You can also add a call to `ThrottleSearchResultRetrieval(TimeSpan)` to specify how much time the scraper will wait before retrieving a page of search results. These can save considerable bandwidth.
```cs
//Waits 500ms before retrieving each result
.ThrottleTargetResultRetrieval(TimeSpan.FromMilliseconds(500))

//Waits 1s before retrieving a new page of search results
.ThrottleSearchResultRetrieval(TimeSpan.FromSeconds(1))
```
# Scrape Result Page Itself
You can scrape the result page by calling `SetResultPageXPaths(...)`. The XPaths specified in this call must be relative to the node specified in `SetIndividualResultNodeXPath(...)`. If a predicate is specified and not met, result node is not scraped.
```cs
.SetResultPageXPaths(new Dictionary<string, string>
{
	{ "item1", "td[1]/a" },
  	{ "item2", "td[1]/a/@href" },
	{ "etc", "td[2]" }
})
```
**Note:** This call can be used in conjunction with the call to `SetTargetPageXPaths(...)` - they are not mutually exclusive. One or the other must be called, however, or no scraping will occur.
# Use Your Own HttpClient
It's often the case that you'll need authentication, cookies, custom headers, etc. to scrape your data. This can be achieved using your own [HttpClient](https://docs.microsoft.com/en-us/dotnet/api/system.net.http.httpclient) to send and receive the scraper's web requests.
## Simple Authentication Example
```cs
using (HttpClientHandler handler = new HttpClientHandler())
{
    handler.Credentials = new NetworkCredential("username", "password");

    using (HttpClient client = new HttpClient(handler))
    {
        ...
        scraper.UseHttpClient(client)
        ...
    }
}
```
### Using a Header
```cs
using (HttpClient client = new HttpClient())
{
    client.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Basic", "encodedPassword");
                
    ...
    scraper.UseHttpClient(client)
    ...
}
```
Please see [official HttpClient docs](https://docs.microsoft.com/en-us/dotnet/api/system.net.http.httpclient) for more information on how to use the HttpClient.