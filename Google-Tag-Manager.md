## CFH Main Account

### User Story
> Ex

### Container
#### Tags
##### Custom HTML Tags
>Fire once per event

|Tag Names |Firing Triggers |Exceptions |Other
|--|-|-|-|
|Custom HTML Tag 21 |Page View 1000 |Custom Event 1001 |-
|Custom HTML Tag 22 |Custom Event 1001 |- |-
Custom HTML Tag 23|Page View 1005|- |-
Custom HTML Tag 24|Page View 1000 |-|This tag also fires right before Custom HTML Tag 25 
Custom HTML Tag 25|Custom Event 1001|- |-

##### Google Ads Conversion Tracking Tags
>* Fire once per event
>* Restricted Data Processing is False (not enabled)
>* The currency code is USD

|Tag Names |Firing Triggers |Conversion ID |Conversion Label |Conversion Value |Enable Conversion Linking |Cookie Prefix |Other
|--|-|-|-|-|-|-|-|
|Google Ads Conversion Tracking Tag 28|Custom Event 1001|1011819768|IUyCCIjSmgIQ-Mm84gM|{{Data Layer Var - transactionTotal 1008}}|TRUE|_gcl|
|Google Ads Remarketing Tag 15|Page View 1002|933633792|3m76COiVvwcQgL6YvQM|N/A|N/A|N/A

##### Universal Analytics Tags

|Tag Names |Firing Triggers | Track Type |GA Settings |Fields to Set |Content Groups |Enable Display Ad Feature |Enable Overriding Settings |Exceptions | Other |
|-|-|-|-|-|-|-|-|-|-|
|Universal Analytics Tag 1|Page View 1000|Page View|GA Settings 1004|Field Name: allowLinker;  Value: true|Index: 1; Content Group: Data Layer Var - pageType 1003|TRUE:heavy_check_mark:|:heavy_check_mark:|Page View 1003|<ul><li> Auto Link Domains: shop.culturesforhealth.com, culturesforhealth.com, cfh-wp.testandgo.io; <li> Use Hash as delimiter: FALSE; <li> Decorate Forms: TRUE:heavy_check_mark:; <li> Use Debug Version: FALSE; <li> Enable Enhanced Link Attribution: FALSE|
|Universal Analytics 14|Page View 1001|Transaction|GA Settings 1004|N/A|N/A|TRUE:heavy_check_mark:|:heavy_check_mark:|Page View 1003||N/A||||
|Universal Analytics Tag 29|Page View 1003|Page View|GA Settings 1009|N/A|N/A|FALSE|N/A|N/A|N/A|N/A|N/A|N/A|
|Universal Analytics Tag 30|Page View 1004|Transaction|GA Settings 1009|N/A|N/A|FALSE|:heavy_check_mark:|N/A|N/A|N/A|N/A|N/A|N/A|

#### Triggers

|Trigger Names |Track Type |This Trigger Fires On |References to this Trigger|
|-|-|-|-|
|Custom Event 1001 |Custom Event |<ul><li>_event matches RegEx (.*)</li><li>URL - URL 1005 contains (/checkout/onepage/success/)</li><li>URL - HOST 1002 does NOT match RegEx (wholesale\.culturesforhealth\.com)</li></ul> |<ul><li>Custom HTML Tag 21</li><li>Custom HTML Tag 22</li> <li>Custom HTML Tag 25</li><li>Google Ads Conversion Tracking Tag 28</li><li>Universal Analytics Tag 14</li></ul>|
|Page View 1000|Page View|All Page Views|<ul><li>Custom HTML Tag 21</li><li>Custom HTML Tag 24</li><li>Universal Analytics Tag 1</li></ul>|
|Page View 1002|Page View|URL - Host 1002(contains culturesforhealth)|Google Ads Remarketing Tag 15|
|Page View 1003|Page View|URL - Host 1002 (matches RegEx wholesale \.culturesforhealth\.com)|<ul><li>Universal Analytics Tag 1</li><li>Universal Analytics Tag 14</li><li>Universal Analytics Tag 29</li></ul>|
|Page View 1004|Page View|URL - Host 1002 (matches RegEx wholesale \.culturesforhealth\.com);  URL - URL 1005|Universal Analytics Tag 30|
|Page View 1005|Page View|URL - URL 1005 (matches RegEx (checkout/cart&#124;firecheckout&#124;contact-us))|Custom HTML Tag 23|

#### Events
* Example
* Example

#### Variables
##### Auto-Event Variables
|Variable Names |Variable Type
|-|-|

##### Data Layer Variables
|Variable Names |Data Layer Variable Name |References to this variable
|-|-|-|
|Data Layer Var - pageType 1003| pageType | <ul><li>Google Analytics Settings 1004</li><li>Google Analytics Settings 1009</li><li>Google Analytics Settings 1010</li><li>Google Analytics Settings 1014</li><li>Universal Analytics Tag 1 </li></ul>
|Data Layer Var - transactionTotal 1008| transactionTotal | <ul><li>Custom HTML Tag 22</li><li>Google Ads Conversion Tag 28</li></ul>
Data Layer Var - visitorld 1011 | visitorld |
##### Google Analytics Settings Variables
|Name|Tracking ID| Enable Display Advertising Features| References to this Variable|
|-|-|-|-|
|Google Analytics Settings 1009|UA-8429780-7|FALSE|<ul><li>Universal Analytics Tag 29</li><li>Universal Analytics Tag 30</li></ul>
|Google Analytics Settings 1010|UA-8429780-9|TRUE:heavy_check_mark:|-|
|Google Analytics Settings 1014|UA-8429780-10|TRUE:heavy_check_mark:|-|
>* Cookie Domain set to auto
>* Content Groups Index: 1;
>* Content Group: {{Data Layer Var - pageType 1003}}
>* Enable Enhanced Ecommerce Features = Use Data Layer
##### HTTP Referrer Variables
|Name| Component Type|
|-|-|
|HTTP Referrer - URL 2017| Full URL|
|HTTP Referrer 1012| Full URL|
##### URL Variables
|Variable Name| Component Type | More Settings(URL SOURCE) | References to this Variable |
|-|-|-|-|
|URL - HOST 1002 | Host Name (Strip 'www.'):heavy_check_mark: |{{URL - URL 1001}} | <ul><li>Custom Event 1001</li><li>Page Views 1002</li><li>Page Views 1003</li><li>Page Views 1004</li> </ul>
|URL - HOST 1015 | Host Name | Page URL / Default | - |
|URL - PATH 1013 | Path | Page URL / Default | - |
|URL - PATH 1016 | Path | Page URL / Default | - |
|URL - URL 1001 | Full URL | Page URL / Default | URL-HOST 1002 |
|URL - URL 1005 | Full URL | Page URL / Default | <ul><li>Custom Event 1001</li><li>Page Views 1004</li><li>Page Views 1005</li></ul> |
|URL 1007 | Full URL | Page URL / Default | - |

***

## CFH Shop Account

### User Story
> Ex

### Container
#### Tags
##### Custom HTML Tags
>Fire once per event

## CFH Blog Account

### User Story
> Ex

### Container
> Culturesforhealth/Learn
#### Tags
##### Custom HTML Tags
>Fire once per event

Primary Knowledge Sources:
1. Ex
2. Ex
3. Ex 