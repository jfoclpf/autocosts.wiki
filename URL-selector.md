[This website has several domains associated with it](https://autocosts.info/domains), all with a TLD extension of .info, or the respective country code and a test version with a TLD extension of .dev. The server side code shall thus forward the page if the entry URL is not correctly typed according to the domain name vs. country code combinatorial rules.

![](https://github.com/jfoclpf/autocosts/blob/expressjs/docs/domains_map_english.jpg?raw=true)

![](https://user-images.githubusercontent.com/3984909/81613773-528a3200-93df-11ea-86bf-851964b77ec4.png)

* The domain is entered in the format http[s]//domainName/CC or simply http[s]//domainName
* If the domain name and Country Code combination is valid renders the page, if not redirect to the URL corresponding to the valid combination
* For a specific Country Code (CC) there is only one single valid combination
* When for a specific CC there is only one associated domain, the URL shall be simply http[s]//domainName (ex: autocustos.pt)
* When a domain name is associated with several CCs, the URL shall be http[s]//domainName/CC. (example http[s]//autocosts.info/AR or http[s]//autocosts.info/CO)
 

