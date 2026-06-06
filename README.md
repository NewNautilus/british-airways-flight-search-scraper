[British Airways Flight Search Scraper](https://apify.com/ecomscrape/british-airways-flight-search-scraper?fpr=data)

# Contact

If you encounter any issues or need to exchange information, please feel free to contact us through the following link:

[My profile](https://apify.com/ecomscrape)

# Britishairways Flight Scraper: Extract Flight Data & Prices Efficiently

## Introduction

British Airways operates flights to 170 destinations worldwide, making it one of Europe's largest airlines and a crucial data source for travel professionals, researchers, and booking platforms. The British Airways Flight Scraper addresses the challenge of manually collecting flight information from the airline's complex booking system, which can be time-consuming and inefficient for businesses requiring regular flight data updates.

This automated tool eliminates the need for manual flight searches, enabling users to gather comprehensive flight information at scale. Whether you're a travel agency tracking competitive pricing, a business analyst monitoring route availability, or a developer building travel applications, this scraper provides reliable access to British Airways' flight data.

## Scraper Overview

The British Airways Flight Scraper is a specialized data extraction tool designed to collect flight information from British Airways' booking platform efficiently. The tool captures data across British Airways' various travel classes and cabin configurations, providing comprehensive flight details that would otherwise require extensive manual research.

**Key Features:**

- Automated flight search result extraction
- Multi-route data collection capability
- Proxy integration for reliable access
- Configurable retry mechanisms for stability
- Structured JSON output format

**Target Users:**

- Travel agencies and booking platforms
- Market research analysts
- Price comparison websites
- Business travel managers
- Aviation industry researchers

The scraper is particularly valuable for organizations that need to monitor flight availability, analyze pricing trends, or maintain up-to-date flight schedules across multiple routes simultaneously.

### Detailed Input and Output Specifications

#### Input Format

Example url 1: [https://www.britishairways.com/travel/book/public/en_vn/flightList?onds=LON-MAN_2025-08-29&ad=1&yad=0&ch=0&inf=0&cabin=M&flex=LOWEST&redemption=false&ond=1](https://www.britishairways.com/travel/book/public/en_vn/flightList?onds=LON-MAN_2025-08-29&ad=1&yad=0&ch=0&inf=0&cabin=M&flex=LOWEST&redemption=false&ond=1)

Example url 2: [https://www.britishairways.com/travel/book/public/en_vn/flightList?onds=LYS-MAN_2025-08-29,MAN-LYS_2025-08-31&ad=1&yad=0&ch=0&inf=0&cabin=M&flex=LOWEST&redemption=false&ond=1](https://www.britishairways.com/travel/book/public/en_vn/flightList?onds=LYS-MAN_2025-08-29,MAN-LYS_2025-08-31&ad=1&yad=0&ch=0&inf=0&cabin=M&flex=LOWEST&redemption=false&ond=1)

Example url 3: [https://www.britishairways.com/travel/book/public/en_vn/flightList?onds=LYS-BER_2025-08-29,BER-LYS_2025-08-31&ad=1&yad=0&ch=0&inf=0&cabin=M&flex=LOWEST&redemption=false&ond=1](https://www.britishairways.com/travel/book/public/en_vn/flightList?onds=LYS-BER_2025-08-29,BER-LYS_2025-08-31&ad=1&yad=0&ch=0&inf=0&cabin=M&flex=LOWEST&redemption=false&ond=1)

Example Screenshot of Flight list by query page:

![](https://images.apifyusercontent.com/pMpy8mzB4Pk7qjVmAYNUZjWnEc10No2I15ErDnxaAhU/w:1800/cb:1/aHR0cHM6Ly9pLmliYi5jby85a0pYMVF0cy9TY3JlZW5zaG90LWZyb20tMjAyNS0wOC0yMS0xMS0xMS0yNC5wbmc.webp)

The scraper accepts JSON configuration with specific parameters:

```
{
  "max_retries_per_url": 2, // Maximum waiting time when accessing the links you provided.
  "proxy": { // Add a proxy to ensure that during the data collection process, you are not detected as a bot.
    "useApifyProxy": true,
    "apifyProxyGroups": [
      "RESIDENTIAL" 
    ],
    "apifyProxyCountry": "SG" // You should choose an Country that coincides with the Country you want to collect data from
  },
  "max_items_per_url": 20,
  "urls": [ // Links to Flight list by query pages.
    "https://www.britishairways.com/travel/book/public/en_vn/flightList?onds=LYS-MAN_2025-08-29,MAN-LYS_2025-08-31&ad=1&yad=0&ch=0&inf=0&cabin=M&flex=LOWEST&redemption=false&ond=1",
    "https://www.britishairways.com/travel/book/public/en_vn/flightList?onds=LON-MAN_2025-08-29&ad=1&yad=0&ch=0&inf=0&cabin=M&flex=LOWEST&redemption=false&ond=1",
    "https://www.britishairways.com/travel/book/public/en_vn/flightList?onds=LYS-BER_2025-08-29,BER-LYS_2025-08-31&ad=1&yad=0&ch=0&inf=0&cabin=M&flex=LOWEST&redemption=false&ond=1"
  ]
}
```

**Input Parameters Explained:**

- **max_retries_per_url**: Controls resilience against temporary access issues
- **proxy settings**: Essential for avoiding bot detection during data collection
- **max_items_per_url**: Limits the number of flight results per search query
- **urls**: Direct links to British Airways flight search result pages with specific route and date parameters

### Output Format

```
[ // List of Flight information
  {
  "flight_events": [
    {
      "event_type": "FLIGHT_SEGMENT",
      "duration": "PT1H",
      "departure_location": {
        "terminal": {
          "name": "5"
        },
        "airport": {
          "code": "LHR",
          "name": "HEATHROW"
        },
        "city": {
          "code": "LON",
          "name": "LONDON",
          "aco_applicable": false
        },
        "country": {
          "code": "GB",
          "name": "UNITED KINGDOM"
        }
      },
      "arrival_location": {
        "terminal": {
          "name": "3"
        },
        "airport": {
          "code": "MAN",
          "name": "MANCHESTER"
        },
        "city": {
          "code": "MAN",
          "name": "MANCHESTER",
          "aco_applicable": false
        },
        "country": {
          "code": "GB",
          "name": "UNITED KINGDOM"
        }
      },
      "departure_date_time": "2025-08-29T22:10:00.000",
      "arrival_date_time": "2025-08-29T23:10:00.000",
      "operating_carrier": {
        "carrier_code": "BA",
        "carrier_name": "British Airways",
        "flight_number": ""
      },
      "marketing_carrier": {
        "carrier_code": "BA",
        "carrier_name": "British Airways",
        "flight_number": "1406"
      },
      "fare_break_point": true,
      "aircraft": {
        "aircraft_code": "32Q",
        "aircraft_name": "Airbus A321 Neo"
      },
      "haul_type": "SHORTHAUL",
      "dominant_segment": true,
      "days_between_departure_arrival": 0
    }
  ],
  "available_cabins_for_option": [
    {
      "availability_in_selling_class": 9,
      "selling_class": {
        "b_a1406": [
          "N"
        ]
      },
      "fare_basis_code": {
        "b_a1406": [
          "NZ0RO"
        ]
      },
      "flight_offer": {
        "link": {
          "href": "https://www.britishairways.com/api/sc4/badotcomadapter-paatwo/rs/v1/flightavailability/search/tx-08-12-1-241fcda1-1d48-4e22-9973-dd656fe2fb84/offers/1",
          "rel": "flightOffer"
        }
      },
      "ticket_flexibility": "SF",
      "tax_inclusive": true,
      "cabin_price": {
        "currency_code": "GBP",
        "lowest_journey_price": 66.32,
        "lowest_segment_price": 66.32,
        "discounted": false,
        "tax_inclusive": true
      },
      "baggage_allowance": [
        {
          "number_of_pieces": 0,
          "type": "CHECKED",
          "baggage_weight": {
            "kilogram": 0,
            "pound": 0
          }
        }
      ],
      "cabin_name": "",
      "scarcity_message": false,
      "sort_position": 1,
      "product_name": "Economy Basic",
      "dominant_cabin": "M",
      "dominant_fare_type": "BASIC"
    },
    {
      "availability_in_selling_class": 9,
      "selling_class": {
        "b_a1406": [
          "N"
        ]
      },
      "fare_basis_code": {
        "b_a1406": [
          "NV2RO"
        ]
      },
      "flight_offer": {
        "link": {
          "href": "https://www.britishairways.com/api/sc4/badotcomadapter-paatwo/rs/v1/flightavailability/search/tx-08-12-1-241fcda1-1d48-4e22-9973-dd656fe2fb84/offers/2",
          "rel": "flightOffer"
        }
      },
      "ticket_flexibility": "SF",
      "tax_inclusive": true,
      "cabin_price": {
        "currency_code": "GBP",
        "lowest_journey_price": 86.32,
        "lowest_segment_price": 86.32,
        "discounted": false,
        "tax_inclusive": true
      },
      "baggage_allowance": [
        {
          "number_of_pieces": 1,
          "type": "CHECKED",
          "baggage_weight": {
            "kilogram": 23,
            "pound": 51
          }
        }
      ],
      "cabin_name": "",
      "scarcity_message": false,
      "sort_position": 2,
      "product_name": "Economy Plus",
      "dominant_cabin": "M",
      "dominant_fare_type": "ECONOMY"
    },
    {
      "availability_in_selling_class": 9,
      "selling_class": {
        "b_a1406": [
          "R"
        ]
      },
      "fare_basis_code": {
        "b_a1406": [
          "RNV2RO"
        ]
      },
      "flight_offer": {
        "link": {
          "href": "https://www.britishairways.com/api/sc4/badotcomadapter-paatwo/rs/v1/flightavailability/search/tx-08-12-1-241fcda1-1d48-4e22-9973-dd656fe2fb84/offers/5",
          "rel": "flightOffer"
        }
      },
      "ticket_flexibility": "SF",
      "tax_inclusive": true,
      "cabin_price": {
        "currency_code": "GBP",
        "lowest_journey_price": 147.82,
        "lowest_segment_price": 147.82,
        "discounted": false,
        "tax_inclusive": true
      },
      "baggage_allowance": [
        {
          "number_of_pieces": 2,
          "type": "CHECKED",
          "baggage_weight": {
            "kilogram": 32,
            "pound": 70
          }
        }
      ],
      "cabin_name": "",
      "scarcity_message": false,
      "sort_position": 4,
      "product_name": "Business",
      "dominant_cabin": "C",
      "dominant_fare_type": "BUSINESS"
    }
  ],
  "duration": "PT1H",
  "days_between_departure_arrival": 0,
  "from_url": "https://www.britishairways.com/travel/book/public/en_vn/flightList?onds=LON-MAN_2025-08-29&ad=1&yad=0&ch=0&inf=0&cabin=M&flex=LOWEST&redemption=false&ond=1"
}, // ... Many other Flight details
]
```

The scraper returns structured data containing four key categories:

**1. Flight Events**

This field captures the core flight schedule information including:

- Flight numbers and airline codes
- Departure and arrival times with timezone information
- Airport codes for origin and destination
- Aircraft type and routing details
- Connection information for multi-leg journeys

**2. Available Cabins For Option**

British Airways offers multiple cabin classes including Euro Traveller (European economy), World Traveller (long-haul economy), Club Europe (European business), and premium cabin options. This field provides:

- Cabin class names and codes
- Availability status for each class
- Upgrade options and restrictions
- Service level indicators

**3. Duration**

Essential timing information for travel planning:

- Total flight duration including connections
- Individual segment durations for multi-leg flights
- Ground time for connections
- Time zone adjustments and local arrival times

**4. Days Between Departure and Arrival**

Critical for international travel planning:

- Calendar day differences accounting for time zones
- Date change indicators for overnight flights
- Total travel time spanning multiple days
- Local date arrival information

## Usage Guide

**Step 1: Prepare Your Input**

Format your search URLs by accessing British Airways' flight search page manually and copying the resulting flight list URLs. Ensure URLs include all necessary parameters for your specific routes and dates.

**Step 2: Configure Proxy Settings**

Set up residential proxies matching your target market geography. This is particularly important when scraping international routes to avoid access restrictions.

**Step 3: Set Appropriate Limits**

Configure `max_items_per_url` based on your needs - higher values provide more comprehensive data but may increase processing time.

**Best Practices:**

- Use country-specific proxy settings matching your search region
- Allow adequate retry attempts for stability (2-3 retries recommended)
- Monitor output for data completeness and adjust parameters accordingly
- Implement appropriate delays between requests to maintain access reliability

**Common Issues and Solutions:**

- **Access Denied**: Verify proxy configuration and country settings
- **Incomplete Data**: Increase retry limits or check URL formatting
- **Timeout Errors**: Reduce items per URL or implement longer timeouts

## Benefits and Applications

**Time Efficiency**: Automates the manual process of flight research, reducing hours of work to minutes of automated data collection.

**Business Applications:**

- **Travel Agencies**: Monitor competitor pricing and availability across multiple routes
- **Corporate Travel**: Track preferred airline options for business travel policies
- **Market Research**: Analyze route popularity and pricing trends over time
- **Booking Platforms**: Maintain updated flight information for customer searches

**Data Accuracy**: Eliminates human error in data transcription while providing structured, consistent output format for integration with existing systems.

**Scalability**: Process multiple routes and date combinations simultaneously, enabling comprehensive market analysis that would be impractical manually.

## Conclusion

The British Airways Flight Scraper transforms complex flight data collection into a streamlined, automated process. By providing structured access to flight schedules, cabin availability, and pricing information, it enables businesses to make data-driven decisions in the competitive travel industry.

Ready to automate your British Airways flight data collection? Start using this powerful scraper to gain competitive insights and improve your travel planning capabilities.

# Your feedback

We are always working to improve Actors' performance. So, if you have any technical feedback about Flight.britishairways Flight Search Scraper or simply found a bug, please create an issue on the Actor's Issues tab in Apify Console.