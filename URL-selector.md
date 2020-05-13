[This website has several domains associated with it](https://autocosts.info/domains), having a TLD extension of .info or the respective country code (ccTLD) and a test version with a TLD extension of .dev. The server side code shall thus forward the page if the entry URL is not correctly typed according to the domain name vs. country code combinatorial rules.

## Terminology

![](https://github.com/jfoclpf/autocosts/blob/expressjs/docs/domains_map_english.jpg?raw=true)

```
protocol://username:password@hostname:port/pathname?search#hash
-----------------------------href------------------------------
                             -----host----
-----------      origin      -------------
```

## Flowchart

![](https://user-images.githubusercontent.com/3984909/81613773-528a3200-93df-11ea-86bf-851964b77ec4.png)

## Procedure

* The domain is entered in the format http[s]//domainName/cc or simply http[s]//domainName, that is
* If the domain name and Country Code combination is valid renders the page, if not redirect to the URL corresponding to the valid combination
* For a specific Country Code (CC) there is only one single valid combination
* When for a specific Country there is a domain with a ccTLD, the URL shall be simply http[s]//domainName (ex: autocustos.pt)
* When for a specific Country there is no domain with a ccTLD, the URL shall be http[s]//domainName/cc. (example http[s]//autocosts.info/ar, http[s]//autocosts.info/co or http[s]//autocustos.info/br)
 

