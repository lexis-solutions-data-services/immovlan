# Immovlan.be Property Scraper

![banner](https://i.imgur.com/IfBw6MF.png)

👋 Welcome to the Immovlan.be Property Scraper, an Apify actor designed to help you gather property listings from [Immovlan.be](https://immovlan.be/). With this actor, you can easily search for properties for sale or rent across Belgium.

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/DevbkY3adMTBuoECt-actor-xsftNkONSolYEHzaU-sRbEMYu6fS-d45f90cbc350fff5742e50b8dfbdd7b0_icon.png" alt="Immovlan.be Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/immovlan" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


## Introduction

## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `0.0.1` |
| **Last Update** | Nov 30, 2025 |

---



The Immovlan.be Property Scraper is a web scraping tool built with Crawlee and Apify, designed to extract property listings from Immovlan.be. It is ideal for renters, buyers, real estate professionals, and market researchers who want to analyze the Belgian property market.

## Use Cases

Here are some typical scenarios in which the Immovlan.be Property Scraper can be useful:

- **Home Seekers**: Find available properties for sale or rent in Belgium
- **Real Estate Professionals**: Monitor property listings and market trends
- **Researchers**: Gather data on property trends and analyze the Belgian real estate market
- **Property Managers**: Stay informed about market rates and competition

## Input 📥

To use this actor, you need to provide the following input:

```json
{
  "startUrls": [
    {
      "url": "https://immovlan.be/en/real-estate?transactiontypes=for-sale,in-public-sale&municipals=antwerp&propertytypes=house&noindex=1"
    }
  ],
  "maxItems": 100,
  "proxyConfiguration": {
    "useApifyProxy": true
  },
  "propertyTypes": ["apartment", "house"],
  "propertySubTypes": ["duplex", "studio"],
  "transactionTypes": ["for-sale"],
  "location": "Brussels",
  "minPrice": 100000,
  "maxPrice": 500000,
  "epcRatings": ["excellent", "good"],
  "minBedrooms": 2,
  "maxBedrooms": 4,
  "sortBy": "priceLowToHigh",
  "isNewConstruction": false,
  "isLifeAnnuity": false,
  "minLivableSurface": 60,
  "maxLivableSurface": 200,
  "minTotalSurface": 80,
  "maxTotalSurface": 300,
  "constructionTypes": ["detachedHouse"],
  "propertyConditions": ["fully-renovated"],
  "providers": ["prouser"],
  "moreOptions": ["hasgarden", "hassolarpanels"]
}
```

## Output 📤

Each extracted property will have a structure similar to:

```json
{
  "url": "https://immovlan.be/en/detail/123456",
  "code": "123456",
  "datePosted": "2024-05-01",
  "postalCode": "1000",
  "latitude": 50.8503,
  "longitude": 4.3517,
  "addressLocality": "Brussels",
  "addressCountry": "Belgium",
  "streetAddress": "Rue de la Loi 1",
  "description": "Spacious apartment in the city center...",
  "image": "https://immovlan.be/images/property123.jpg",
  "floorSizeUnitCode": "M2",
  "floorSizeValue": 120,
  "numberOfRooms": 4,
  "numberOfBathroomsTotal": 2,
  "price": 350000,
  "priceCurrency": "EUR",
  "energyConsumption": "A",
  "vatApplied": false,
  "projectName": "Central Park Residence",
  "projectPrice": "350,000 EUR",
  "projectLivableSurface": "120 m²",
  "projectUrl": "https://immovlan.be/en/project/central-park",
  "isSold": false,
  "contactName": "John Doe",
  "contactPhone": "+32 123 456 789"
}
```

## FAQ 💬

- **What is Immovlan.be?**
  Immovlan.be is one of Belgium's leading real estate platforms, listing properties for sale and rent across the country.

- **What types of properties can the scraper find?**
  The scraper can extract all types of properties listed on Immovlan.be, including apartments, houses, land, business properties, garages, investment properties, and more.

- **Can I filter by location, price, or property type?**
  Yes! Use the input fields to filter by location, price range, property type, and many other criteria.

- **What if the website changes?**
  If Immovlan.be changes its structure, the scraper may need to be updated. Please report any issues or request updates via Apify or contact Lexis Solutions.

## Need to scrape other real estate platforms?

Here are some other real estate scrapers you might find useful:

- [Pararius (Netherlands)](https://apify.com/lexis-solutions/pararius-scraper)
- [Kamernet (Netherlands)](https://apify.com/lexis-solutions/kamernet-nl-scraper)
- [Flatfox (Switzerland)](https://apify.com/lexis-solutions/flatfox-ch-properties-scraper)
- [Boligsiden (Denmark)](https://apify.com/lexis-solutions/boligsiden-dk-scraper)
- [Hemnet (Sweden)](https://apify.com/lexis-solutions/hemnet-se-scraper)

---

👀 **Got feedback or need an extension?**

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us via [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)
