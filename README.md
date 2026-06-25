[Healthcare Intelligence Scraper](https://apify.com/technicaldost/healthcare-intelligence-scraper?fpr=data)

# Healthcare Intelligence Platform Scraper

Aggregate healthcare provider data from the public NPI (National Provider Identifier) Registry. Search by specialty, location, or specific NPI numbers.

## 🎯 Features

- **NPI Registry Access**: Official CMS government database
- **Specialty Search**: 14+ medical specialties
- **Location Filtering**: State, city, ZIP code
- **Provider Types**: Individual and organization
- **Contact Details**: Phone, fax, addresses

## 📥 Input

```
{
    "searchType": "specialty",
    "specialties": ["cardiology", "pediatrics"],
    "location": { "state": "CA", "city": "Los Angeles" },
    "providerType": "individual",
    "maxResults": 1000
}
```

## 📤 Output

```
{
    "npi": "1234567890",
    "entityType": "Individual",
    "firstName": "John",
    "lastName": "Smith",
    "credential": "MD",
    "specialty": "Cardiology",
    "practiceAddress": {
        "address1": "123 Medical Center Dr",
        "city": "Los Angeles",
        "state": "CA",
        "postalCode": "90001"
    },
    "phone": "555-123-4567",
    "source": "NPI Registry",
    "scrapedAt": "2024-01-15T10:30:00Z"
}
```

## 🏥 Supported Specialties

Cardiology, Dermatology, Family Medicine, Internal Medicine, Neurology, Obstetrics, Oncology, Ophthalmology, Orthopedics, Pediatrics, Psychiatry, Radiology, Surgery, Urology

## 📊 Pricing

**Suggested**: $0.001 per provider

## ✅ Legal Compliance

Uses official NPI Registry public API from CMS.gov. All data is publicly available government information.