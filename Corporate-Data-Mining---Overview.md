Some place to stuff info and experiments on capturing public corporate data

- [Sources](#sources)
- [Outputs](#outputs)

## Sources

- JSE
- Shipping data
  - manifests
  - ship registrations, AIS

### Gazettes from Government Printing Works

- Government Gazette
  - National Gazette
  - Regulation Gazette
  - Extraordinary Gazette
  - ...containing...
    - Board notices
    - General Notices
    - Government Notice
    - Proclamations
- Liquor License Gazette
  - Gauteng - Applications for liquor licenses
  - Northern Cape - Notice of Intention to apply
  - National - Notice of application for license
  - National - Notice of application for removal of license
- Legal Gazette
  - Legal A Gazettes
    - Deceased Estate notices
    - Insolvency and Company Act notices
    - Business Notices, Company Notices, Court Orders, Liquidator's notices
  - Legal B Gazettes
    - Public Auctions
    - Execution Sales
  - Legal C Gazettes
    - Registration of a Political Party
- Provincial Gazette
  - Same role as govt gazette at provincial level
- Tender Bulletin
- Road Carrier Permits
  - format: (1) Application number; (2) the name of the applicant and ID number; (3) the place where the applicant conducts his business or wishes to conduct his business, as well as his postal address; (4) the nature of the application; (5) the number and type of vehicles, including the carrying capacity or gross vehicle mass of the vehicles involved in the application; (6) the class or classes of goods that are conveyed or that are to be conveyed; (7) the points between or the route or routes along or the area or areas within which the road transportation is conducted or the proposed road transportation is to be conducted;

## Outputs

Any temporary relation should have the data attached. In the long term it's important to know where a datum came from (provenance) e.g. the Gazette Number, the Notice Number in the gazette, perhaps the URL where the gazette was downloaded from.

- Identities - sometimes with, sometimes without ID numbers
  - Names
    - All unique occurrences can be saved to catch different forms
    - Name changes (at least surname) are published in National? Gazettes
  - phone numbers, email addresses, contact nature (e.g. sometimes spokesperson, sometimes technical)
- Companies
  - Names
  - Addresses
- Addresses
  - Postal
  - Physical
    - Sometimes as part of Road Carrier Permit route
    - Often as part of license application or insolvency notice
- ID number to Address relation
  - at a certain point in time (roughly `publication date minus notice period for given publication`)
  - Often as part of license application or insolvency notice
- Company to address relation
- ID number to company relation
- Lawyers acting for companies? e.g. in court orders or liquidation notices