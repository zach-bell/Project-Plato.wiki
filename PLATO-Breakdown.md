# How does PLATO play with pages?
Our project utilizes three subsystems working in an orchestrated effort to breach the sanitation efforts of the web page and discover vulnerabilities of the web interface before malicious attackers can.

## Web crawler
Supplied a URL for a reachable web page, PLATO immediately goes to work scrapping the web page for its different tags. Parsing the website, it looks for input fields that could potentially be exploited in their system. This breakdown is then passed down to our java site interface subsystem that begins communication with the website based on these findings. Later this subsystem will be fed the results from the java site interface and supplied to the SQL java interaction subsystem to construct the next queries for injection.

## Java site interface
With the parsed html and exploitable input fields marked for our system, our Java site interface acts as our gateway to their website. From this interface, we can perform actions assuming the role of a standard user within the web page's system. Our Java pseudo-user will make form submissions based off of injections prepared by our SQL java interaction subsystem. The results will be passed onto the web crawler for parsing.

## SQL java interaction
With our java site interface subsystem preparing the portal of interaction with the web page, the SQL java interaction subsystem generates SQL embedded inputs that will be used to attempt an SQL injection attack on the web page specified. The queries will be supplied to the java site interface and then passed on to the web page from there. Results from queries will be supplied by the web crawler and will then be used to determine the next volley of injections that will be supplied to the java site interface for testing.