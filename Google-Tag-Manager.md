## CFH Main View

### User Story
> Ex

### Container
#### Tags
* Custom HTML Tags
>Fire once per event

|Tag Names |Firing Triggers |Exceptions |Other
|--|-|-|-|
|Custom HTML Tag 21 |Page View 1000 |Custom Event 1001 |-
|Custom HTML Tag 22 |Custom Event 1001 |N/A |-
Custom HTML Tag 23|Page View 1005|N/A |-
Custom HTML Tag 24|Page View 1000 |N/A|This tag also fires right before Custom HTML Tag 25 
Custom HTML Tag 25|Custom Event 1001|N/A |-

* Google Ads Conversion Tracking Tags
>* Fire once per event
>* Restricted Data Processing is False (not enabled)
>* The currency code is USD

|Tag Names |Firing Triggers |Conversion ID |Conversion Label |Conversion Value |Enable Conversion Linking |Cookie Prefix |Other
|--|-|-|-|-|-|-|-|
|Google Ads Conversion Tracking Tag 28|Custom Event 1001|1011819768|IUyCCIjSmgIQ-Mm84gM|{{Data Layer Var - transactionTotal 1008}}|TRUE|_gcl|
|Google Ads Remarketing Tag 15|Page View 1002|933633792|3m76COiVvwcQgL6YvQM|N/A|N/A|N/A

* Universal Analytics Tags

|Tag Names |Firing Triggers | Track Type |GA Settings |Fields to Set |Content Groups |Enable Display Ad Feature |Enable Overriding Settings |Exceptions | Other | - | - | - |
|-|-|-|-|-|-|-|-|-|-|-|-|-|
|-|-|-|-|-|-|-|-|-|Use Hash as delimiter|Decorate Forms|Use Debug Version|Enable Enhanced Link Attribution|
|Universal Analytics Tag 1|Page View 1000|Page View|GA Settings 1004|Field Name: allowLinker;  Value: true|Index: 1; Content Group: Data Layer Var - pageType 1003|TRUE|[x]|Page View 1003|shop.culturesforhealth.com, culturesforhealth.com, cfh-wp.testandgo.io|FALSE|TRUE|FALSE|FALSE
|Universal Analytics 14|Page View 1001|Transaction|GA Settings 1004|N/A|N/A|TRUE|[x]|Page View 1003|
|Universal Analytics Tag 29|Page View 1003|Page View|GA Settings 1009|N/A|N/A|FALSE|N/A|N/A|
|Universal Analytics Tag 30|Page View 1004|Transaction|GA Settings 1009|N/A|N/A|FALSE|[x]|N/A|
|Universal Analytics Tags 1(CONT.) OTHER|
|Auto Link Domains|Use Hash as delimiter|Decorate Forms|Use Debug Version|Enable Enhanced Link Attribution|
|shop.culturesforhealth.com, culturesforhealth.com, cfh-wp.testandgo.io|FALSE|TRUE|FALSE|FALSE
#### Triggers
#### Events

* Example
* Example

***

Primary Knowledge Sources:
1. Ex
2. Ex
3. Ex 