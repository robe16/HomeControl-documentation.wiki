# Overview

-- coming soon --
News information is retrieved from the News API. The articles from selected news publishers are retrieved using "news_sources" value from the [[Users Configuration|HomeControl Server: Configuration: Users]] file.

Information is requested from the data sources ad hoc to ensure the most up to date news articles are returned to the client. At present, a user is required in the request and no fallback/default "news_sources" lists is used.

# Data structure

News information is used in a set data structure within the HomeControl-server and is shared to the requesting clients in the same structure. The python module(s) for retrieving news data from online sources convert the incoming data to suit the required specification.

Example data structure for news is shown below:

    **COMING SOON**

 -

    {
        "news_articles": {
            "_source_name_": {
                "source_details": {
                    "name": "",
                    "description": "",
                    "url": "",
                    "category": "",
                    "logos": {
                        "small": "",
                        "medium": "",
                        "large": ""
                    }
                },
                "articles": {}
            },
            "_source_name_": {
                "source_details": {...}
                "articles": {...}
            },
            ...
        }
    }

# Data Sources

The following data sources are used to retrieve the necessary information:

* News API: https://newsapi.org/