On this page, you will find all the answers to yours questions.
If you don't find a solution to your problem, feel free to contact the [support team](mailto:amandine.tridou-ext@coface.com).
This page will be often updated so check it regularly.

# Connection
### Are ICON APIs secure ?
It's managed via an apikey authentication. An api key is linked to ONE user on ONE environment.
### How can I have an api key ?
1. If you don't have one, request an user account to our [support team](https://information.coface.com/en-gb/contact).
2. Connect yourself to the [website](https://information.ua.coface.com/en-gb/login).
3. In your user profile, create an unique API key to access the ICON APIs by clicking on the dedicated button.
### How do I change my api key (forgotten or compromised) ?
1. Connect yourself to the [website](https://information.ua.coface.com/en-gb/login).
1. In your user profile, create an new unique API key to access the ICON APIs by clicking on the dedicated button.

***

# Commons rules

***

# Searching companies
### I wants to work with a company, does Coface know about it ?
Two cases :
1. You know an legal identifier for the company
* Check if Coface handle the identifiers via the endpoint /​country​/{country_iso_code}​/identifiers. Store the id of the identifier.
* Search the company with /company by filtering by identifier_type and identifier_value
1. You know only the name of the company
* Search the company with /companies and check if you can find it.

***
# Ordering process
### I wants to order a product but I can remembers it code.
There is two ways to retrieve this info.
1. All the product code are stored in the settings table CC8800. The endpoint /codedvalues/CC8800 will give you all the products of Coface (not only those available for you)
1. The endpoint /company with the parameter show_available_creditreport_products and/or show_available_monitoring_products to = true will tell you which product you can order.
### I wants to know which product I can order
The endpoint /company with the parameter show_available_creditreport_products and/or show_available_monitoring_products to = true will tell you which product you can order.
### My order gets cancelled
There can be multiple reason for that.
- Check on your contract if the product you want is allowed.
- Check on your contract if the product you want is available for this company.
***
# Monitoring process
### I wants to order a product but I can remembers it code.
There is two ways to retrieve this info.
1. All the product code are stored in the settings table CC8800. The endpoint /codedvalues/CC8800 will give you all the products of Coface (not only those available for you)
1. The endpoint /company with the parameter show_available_monitoring_products to = true will tell you which product you can order.
### I want to monitor a company 
 