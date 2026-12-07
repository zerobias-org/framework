**MUST:** Providers MUST publicly share up-to-date information about the cloud service offering in both human-readable and JSON formats, including at least the following information that is available and applicable:

**Applies to:** Class A, Class B, Class C (Providers)

**Audience:** General Provider Responsibilities. These rules apply to providers for FedRAMP Certifications of any type.

### Notes

- Generally, this information should be available on a public webpage or publicly shared in a FedRAMP-compatible trust center.
- The JSON data for this rule will be consumed by FedRAMP and agency GRC tools using automation with web-based tools. Do not expect FedRAMP or your customers to download this data directly, it should be accessible for common web frameworks. FedRAMP strongly recommends that application engineering experts be involved in making public JSON data and the related information available in a way that can work with web-based applications.

### Artifacts

- URL to the human-readable data.
- URL to the machine-readable data.

### Related

- CDS-CSO-SVC
- CCM-OCR-NRD

### Schema

```json
{
  "name": "FedRAMP Certification Package Overview (FRC-CSO-PKG)",
  "url": "https://fedramp.gov/schemas/fedramp-certification-package-overview-schema-2026-06-24.json"
}
```

## Class A



### Following information

- FedRAMP ID
- Service Model
- Deployment Model
- Business Category
- UEI Number
- Sales Contact Information
- Security Contact Information
- Product Website Link
- Link to Product Logo (must be a valid image link, properly named, that will display in a browser without processing - transparent PNG preferred)
- Overall Service Description
- Detailed list of specific services and their security categories (see CDS-CSO-SVC (Public Service List))
- Overview of documentation supplied by the provider for the cloud service offering
- Link to Trust Center landing page that includes instructions on accessing information in the trust center
- Next Ongoing Certification Report date (see CCM-OCR-NRD (Next Report Date))

## Class B



### Following information

- FedRAMP ID
- Service Model
- Deployment Model
- Business Category
- UEI Number
- Sales Contact Information
- Security Contact Information
- Product Website Link
- Link to Product Logo (must be a valid image link, properly named, that will display in a browser without processing - transparent PNG preferred)
- Overall Service Description
- Detailed list of specific services and their security categories (see CDS-CSO-SVC (Public Service List))
- Overview of documentation supplied by the provider for the cloud service offering
- Link to Trust Center landing page that includes instructions on accessing information in the trust center
- Next Ongoing Certification Report date (see CCM-OCR-NRD (Next Report Date))
- Link to Secure Configuration Guidance
- Current FedRAMP Recognized independent assessment service

## Class C



### Following information

- FedRAMP ID
- Service Model
- Deployment Model
- Business Category
- UEI Number
- Sales Contact Information
- Security Contact Information
- Product Website Link
- Link to Product Logo (must be a valid image link, properly named, that will display in a browser without processing - transparent PNG preferred)
- Overall Service Description
- Detailed list of specific services and their security categories (see CDS-CSO-SVC (Public Service List))
- Overview of documentation supplied by the provider for the cloud service offering
- Link to Trust Center landing page that includes instructions on accessing information in the trust center
- Next Ongoing Certification Report date (see CCM-OCR-NRD (Next Report Date))
- Link to Secure Configuration Guidance
- Current FedRAMP Recognized independent assessment service

## Defined terms

- **Cloud Service Offering:** A specific, packaged cloud computing product or service supplied by a cloud service provider for use by customers, that is the subject of a FedRAMP Certification.
- **Trust Center:** A secure repository or service used by cloud service providers to store and share FedRAMP Certification Data. Trust centers are the complete and definitive source for FedRAMP Certification Data and must follow the FedRAMP Certification Data Sharing rules to be FedRAMP-compatible.
