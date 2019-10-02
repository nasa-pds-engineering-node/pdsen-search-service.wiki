# Abstract

The purpose of developing PDS Search API definition and set of guidelines is to encourage application developers to have resources accessible to them via a RESTful HTTP interface based upon a consistent set of syntax and best practices. To allow for smooth, seamless integration of PDS search applications, as well as provide the simplest possible experience for developers and scientist attempting to access these applications.

PDS Search APIs SHOULD follow consistent design guidelines to make using them easy and intuitive.

The eventual goal of this specification is for it to be defined using the [OpenAPI Specification](https://github.com/OAI/OpenAPI-Specification).

# Table of Contents

TBD

# Reference Documents

Several websites and documents were used as references for designing this API and the accompanying guidelines, including:
1. [Open API Initiative](https://www.openapis.org/)
2. [Open APIs Specification](http://spec.openapis.org/oas/v3.0.2)
3. [Microsoft API Guidelines](https://github.com/Microsoft/api-guidelines/blob/master/Guidelines.md)
4. [Microsoft API Design Best Practices](https://docs.microsoft.com/en-us/azure/architecture/best-practices/api-design)
5. [NASA Earth Data APIs](https://earthdata.nasa.gov/collaborate/open-data-services-and-software/api)
6. [Google Custom Search REST API](https://developers.google.com/custom-search/v1/using_rest)
7. More TBD

# Application of Guidelines

TBD description of expectations of application of these guidelines into practice

# Making an HTTP Request

The basic implementation of the PDS Search APIs is more of a REST-like interface in that the API provides a single URI that acts as the search application endpoint. See the [Advanced PDS Search REST API](#Advanced-PDS-Search-REST-API)

You can retrieve results for a particular search by sending an HTTP GET request to its URI. You pass in the details of the search request as query parameters. In an attempt to provide a consistent URI across discipline nodes, the following PDS Search API URI should be used where possible:

```
https://{node.domain}/search/?{query.parameters}
```

Here is an example request to search for `mars` data at pds.nasa.gov:
```
https://pds.nasa.gov/search/?q=mars
```

Where possible, using this consistent URI is preferred, but in the event that is not possible, a table of HTTP Request endpoints will be maintained for the entire PDS. 

# Query Parameter Guidelines


# Advanced PDS Search REST API

TBD a more RESTful approach to searching the registry

# Acknowledgements

Portions of these guidelines were adapted from [Microsoft API Guidelines](https://github.com/Microsoft/api-guidelines/blob/master/Guidelines.md) licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/)