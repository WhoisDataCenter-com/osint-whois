# OSINT WHOIS API

Access 66 WHOIS and domain intelligence API endpoints from WhoisDataCenter.

Search current WHOIS records, live registry data, historical WHOIS records, ownership changes, reverse WHOIS, domain intelligence, bulk operations, domain feeds, monitoring, search, and downloadable domain datasets.

Built for OSINT researchers, cybersecurity teams, threat intelligence companies, investigators, fraud analysts, brand protection teams, domain professionals, due diligence companies, and developers.

## API Overview

The WhoisDataCenter API provides 66 endpoints across 9 main categories:

| Category | Endpoints |
|---|---:|
| Core WHOIS | 6 |
| Reverse WHOIS | 11 |
| Domain Intelligence | 12 |
| Historical Data | 11 |
| Bulk Operations | 10 |
| Data Feeds | 4 |
| Search | 2 |
| Monitoring | 2 |
| Download | 8 |
| Total | 66 |

## Base URL

```text
https://api.whoisdatacenter.com/v4
```

## Authentication

All API endpoints use API key authentication with a Bearer token.

Add your API key to the `Authorization` header:

```text
Authorization: Bearer YOUR_API_KEY
```

Never publish your real API key on GitHub or in public code.

## Get Your Free API Key

Create your free WhoisDataCenter account and get your API key:

```text
https://app.whoisdatacenter.com/sign-up
```

## Quick Start

Get the latest saved WHOIS record for a domain:

```bash
curl -X GET "https://api.whoisdatacenter.com/v4/domain/whois?domain=example.com" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Accept: application/json"
```

## Response Formats

The API supports:

- JSON
- XML
- CSV

JSON is used by default.

Example:

```text
https://api.whoisdatacenter.com/v4/domain/whois?domain=example.com
```

XML:

```text
https://api.whoisdatacenter.com/v4/domain/whois?domain=example.com&format=xml
```

CSV:

```text
https://api.whoisdatacenter.com/v4/domain/whois?domain=example.com&format=csv
```

# All 66 API Endpoints

## 1. Core WHOIS

6 endpoints for current, live, historical, timeline, parsed, and raw WHOIS data.

### 1. WHOIS Lookup

Returns the latest saved WHOIS record for a domain.

### 2. Live WHOIS Lookup

Fetches fresh WHOIS information directly from the registry in real time.

### 3. Historical WHOIS

Returns archived WHOIS records collected over past years.

### 4. WHOIS Timeline

Shows a chronological timeline of WHOIS field changes.

### 5. Parsed WHOIS

Returns clean and structured WHOIS data.

### 6. Raw WHOIS

Returns the original raw WHOIS record.

---

## 2. Reverse WHOIS

11 endpoints for finding domains connected to WHOIS information.

### 7. Reverse WHOIS by Email

Find domains connected to an email address.

### 8. Reverse WHOIS by Phone

Find domains connected to a phone number.

### 9. Reverse WHOIS by Name

Find domains connected to a registrant name.

### 10. Reverse WHOIS by Company

Find domains connected to a company or organization.

### 11. Reverse WHOIS by Keyword

Search WHOIS records using a keyword.

### 12. Reverse WHOIS by Nameserver

Find domains using a specific nameserver.

### 13. Reverse WHOIS by DNS

Find domains connected through DNS information.

### 14. Domain EPP Status

Get EPP status information for a domain.

### 15. Domain Name Search

Search for domain names.

### 16. Domain Latest Record

Get the latest available WHOIS record for a domain.

### 17. Reverse WHOIS by Address

Find domains connected to a physical address.

---

## 3. Domain Intelligence

12 endpoints for domain ownership, contacts, registrar, privacy, dates, age, status, and changes.

### 18. Domain Ownership

Get available domain ownership information.

### 19. Domain Contact

Get available contact information connected to a domain.

### 20. Registrar Information

Get registrar details for a domain.

### 21. Registrant Information

Get registrant information for a domain.

### 22. WHOIS Privacy Detection

Check whether WHOIS privacy protection is being used.

### 23. WHOIS Availability

Check WHOIS data availability.

### 24. WHOIS Status

Get domain status information.

### 25. WHOIS Expiry

Get domain expiry information.

### 26. WHOIS Creation Date

Get the domain creation date.

### 27. WHOIS Updated Date

Get the last WHOIS update date.

### 28. WHOIS Age

Calculate or retrieve the age of a domain.

### 29. WHOIS Change Detection

Detect changes in WHOIS information.

---

## 4. Historical Data

11 endpoints for researching past ownership, registrars, nameservers, contacts, companies, countries, and other historical WHOIS information.

### 30. WHOIS Diff

Compare WHOIS records and identify changes.

### 31. WHOIS Snapshot

Get a WHOIS snapshot from a specific point in history.

### 32. Ownership History

Research past domain ownership information.

### 33. Registry Source

Get registry source information.

### 34. TLD Information

Get information about a top-level domain.

### 35. Nameserver History

Track historical nameserver changes.

### 36. Registrar History

Track historical registrar changes.

### 37. Email History

Research historical WHOIS email information.

### 38. Phone History

Research historical WHOIS phone information.

### 39. Company History

Research historical company and organization information.

### 40. Country History

Track historical country information connected to WHOIS records.

---

## 5. Bulk Operations

10 endpoints for processing multiple domains and WHOIS records.

### 41. Bulk WHOIS Lookup

Look up WHOIS data for multiple domains.

### 42. Bulk Historical WHOIS

Get historical WHOIS data for multiple domains.

### 43. Bulk Reverse WHOIS

Run reverse WHOIS searches in bulk.

### 44. Bulk Export

Export WHOIS data in bulk.

### 45. Bulk Monitoring

Monitor multiple domains for WHOIS changes.

### 46. Bulk Change Detection

Detect WHOIS changes across multiple domains.

### 47. Bulk Live Lookup

Run live WHOIS lookups for multiple domains.

### 48. Bulk Parsed WHOIS

Get structured parsed WHOIS data in bulk.

### 49. Bulk Raw WHOIS

Get raw WHOIS records in bulk.

### 50. Bulk Snapshot

Get WHOIS snapshots for multiple domains.

---

## 6. Data Feeds

4 endpoints for accessing fresh domain datasets.

### 51. Newly Registered Domains

Access newly registered domain data.

### 52. Expiring Domains

Access domains approaching expiration.

### 53. Updated Domains

Access domains with recently updated WHOIS records.

### 54. Domains Only

Access domain-name-only datasets.

---

## 7. Search

2 endpoints for searching WHOIS records.

### 55. WHOIS Search

Search WHOIS records using supported search parameters.

### 56. WHOIS Batch Search

Run WHOIS searches for multiple inputs in one request.

---

## 8. Monitoring

2 endpoints for monitoring WHOIS changes and alerts.

### 57. Start WHOIS Monitoring

Start monitoring a domain for WHOIS changes.

### 58. Check WHOIS Alerts

Check available WHOIS monitoring alerts.

---

## 9. Download

8 endpoints for downloading WHOIS and domain datasets.

### 59. Download NRD

Download newly registered domain data.

### 60. Download Updated Domains

Download recently updated domain data.

### 61. Download Expiring Domains

Download expiring domain data.

### 62. Download Proxy Removed

Download domains where WHOIS privacy or proxy protection was removed.

### 63. Download Clean Domains

Download clean domain datasets.

### 64. Download Create-Date Domains

Download domains organized by creation date.

### 65. Download Query-Time Domains

Download domains organized by WHOIS query time.

### 66. Download Free Domains

Download available free domain datasets.

# Popular OSINT WHOIS APIs

## Live WHOIS Lookup

Get fresh WHOIS information directly from the registry.

```http
GET https://api.whoisdatacenter.com/v4/domain/whois/live
```

Example:

```bash
curl -X GET "https://api.whoisdatacenter.com/v4/domain/whois/live?domain=example.com" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

## Historical WHOIS

Access archived WHOIS records from past years.

```http
GET https://api.whoisdatacenter.com/v4/domain/whois/historical
```

Example:

```bash
curl -X GET "https://api.whoisdatacenter.com/v4/domain/whois/historical?domain=example.com" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

## WHOIS Timeline

See a chronological timeline of WHOIS changes and track exactly what changed over time.

```http
GET https://api.whoisdatacenter.com/v4/domain/whois/timeline
```

Example:

```bash
curl -X GET "https://api.whoisdatacenter.com/v4/domain/whois/timeline?domain=example.com" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

## Parsed WHOIS

Get clean and structured WHOIS data.

```http
GET https://api.whoisdatacenter.com/v4/domain/whois/parsed
```

Example:

```bash
curl -X GET "https://api.whoisdatacenter.com/v4/domain/whois/parsed?domain=example.com" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

## Raw WHOIS

Get the original raw WHOIS record.

```http
GET https://api.whoisdatacenter.com/v4/domain/whois/raw
```

Example:

```bash
curl -X GET "https://api.whoisdatacenter.com/v4/domain/whois/raw?domain=example.com" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

# OSINT Use Cases

The OSINT WHOIS API can be used for:

- Domain ownership research
- Historical WHOIS investigations
- Cybersecurity investigations
- Threat intelligence
- OSINT research
- Fraud detection
- Brand protection
- Phishing investigations
- Malicious domain research
- Domain infrastructure research
- Registrar tracking
- Nameserver tracking
- Contact history research
- Due diligence
- Digital forensics
- Domain portfolio research
- Domain monitoring
- Ownership change detection

# WHOIS Timeline Example

The WHOIS Timeline API can show exact changes between historical records.

Example registrar change:

```json
{
  "domain_registrar_name": {
    "from": "GoDaddy.com LLC",
    "to": "WorthyDomains LLC"
  }
}
```

Example nameserver change:

```json
{
  "name_server_1": {
    "from": "old-ns.example.com",
    "to": "new-ns.example.com"
  }
}
```

Example registrant country change:

```json
{
  "registrant_country": {
    "from": "US",
    "to": "GB"
  }
}
```

# Historical WHOIS vs WHOIS Timeline

| Historical WHOIS | WHOIS Timeline |
|---|---|
| Returns past WHOIS records | Returns a chronological change timeline |
| Shows historical snapshots | Shows exact changes between snapshots |
| Useful for full historical research | Useful for quickly finding what changed |
| Includes WHOIS data from different dates | Includes old and new values |

# Example JSON Response

```json
{
  "execution_time_ms": 2076,
  "status": true,
  "data": {
    "domain_name": "example.com",
    "query_time": "2026-05-12 11:27:03",
    "dates": {
      "create_date": "1995-08-14",
      "update_date": "2025-08-14",
      "expiry_date": "2027-08-13"
    },
    "registrar": {
      "id": "376",
      "name": "Example Registrar",
      "url": "https://example-registrar.com",
      "whois_server": "whois.example-registrar.com"
    },
    "nameservers": [
      "ns1.example.com",
      "ns2.example.com"
    ],
    "statuses": [
      "clientTransferProhibited"
    ]
  }
}
```

The exact response structure depends on the endpoint being used.

# HTTP Methods

The API uses both GET and POST requests depending on the endpoint.

Examples:

```text
GET  WHOIS Lookup
GET  Historical WHOIS
GET  WHOIS Timeline
GET  Reverse WHOIS
POST Bulk WHOIS Lookup
POST WHOIS Batch Search
POST Start WHOIS Monitoring
```

# Security

Always keep your API key private.

Do not:

- Add a real API key to a public GitHub repository.
- Put your API key directly in frontend JavaScript.
- Share your API key in screenshots.
- Commit API keys to source control.

Use:

```text
Authorization: Bearer YOUR_API_KEY
```

# OpenAPI

This repository can include an OpenAPI specification:

```text
openapi.yaml
```

The OpenAPI file can help developers use the API with:

- Swagger
- Postman
- API testing tools
- Code generators
- AI coding tools
- API gateways

# Repository Structure

```text
OSINT-WHOIS-API/
├── README.md
├── openapi.yaml
├── LICENSE
├── docs/
│   ├── core-whois.md
│   ├── reverse-whois.md
│   ├── domain-intelligence.md
│   ├── historical-data.md
│   ├── bulk-operations.md
│   ├── data-feeds.md
│   ├── search.md
│   ├── monitoring.md
│   └── downloads.md
└── examples/
    ├── curl.md
    ├── python.md
    ├── javascript.md
    ├── php.md
    └── nodejs.md
```

# Official Documentation

```text
https://whoisdatacenter.com/api-docs/
```

# Get Your Free API Key

```text
https://app.whoisdatacenter.com/sign-up
```

# Support

```text
https://whoisdatacenter.com/contact-us/
```

# About WhoisDataCenter

WhoisDataCenter provides WHOIS lookup, live WHOIS data, historical WHOIS records, WHOIS timelines, parsed WHOIS, raw WHOIS, reverse WHOIS, domain intelligence, historical domain data, bulk WHOIS operations, domain feeds, search, monitoring, and downloadable domain datasets.

Website:

```text
https://whoisdatacenter.com
```
