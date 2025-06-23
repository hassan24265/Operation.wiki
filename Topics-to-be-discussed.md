To be discussed at W2IT Meetings
1.	Metadata Management and Catalogue Synchronization
•	Different contents in GDCs: https://jira.wmo.int/browse/WI-55 
•	Persistent presence of outdated topics in catalogues
•	Lack of synchronization between catalogues
•	WCMP2 records rejected by GDC [WCMP2 records produced using the wis2box dataset editor are rejected by the GDC when the data-policy is recommended · Issue #935 · World-Meteorological-Organization/wis2box](https://github.com/World-Meteorological-Organization/wis2box/issues/935). Can we have a predefined license for ICAO ?
•	Recommendations to improve metadata quality and alignment across nodes
2.	GCs retention
•	Add optional cache-duration attribute to notification message [Add optional cache-duration attribute to notification message. · Issue #71 · wmo-im/wis2-notification-message](https://github.com/wmo-im/wis2-notification-message/issues/71#issuecomment-2939264269)
•	Add identification of Global Caches to WNM [Add identification of Global Caches to WNM · Issue #156 · wmo-im/wis2-notification-message](https://github.com/wmo-im/wis2-notification-message/issues/156#issuecomment-2939260318), and [add identification of Global Caches to WNM · Issue #190 · wmo-im/wis2-guide](https://github.com/wmo-im/wis2-guide/issues/190#issuecomment-2939268850)
3.	Publishing historical data in WIS2
Should historical data, such as climate and hydrology time series, be published through WIS2, and if so, how can this be done effectively?
4.	Handling of Discontinued Data
•	Procedures for retiring datasets:
o	Update WCMP2 notification with an end-date?
o	Send WCMP2 delete notification?
•	Best practices and potential impact on subscribers (update the cookbook?)
5.	Fixed IP Address for Global Services (GS)
•	Some GS are using multiple IP addresses (e.g, JMA is using 6 IP addresses) 
•	Is there a recommendation or best practice for Global Services to use a single fixed IP address or a narrow range of known IPs?
•	Agreement on a recommendation or guideline for IP management by Global Services.
•	Possibly draft a cookbook section or implementation note on IP address practices and expectations for both publishers and consumers.
6.	Global Replay
