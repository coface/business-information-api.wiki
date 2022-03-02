# Make an order
The request to make an order is _RequestedOrderDetails_. 
When you place an order you have the possibility to choose some options.

 **research_instructions**
It's an indication of when you need this information.
| Value  | Meaning |
| ------------- | ------------- |
| immediate_no_research  | I don't want to wait. So if you can not give the answer immediately don't do it.  |
| immediate_if_available_research_otherwise | Give me what data you have, if you have any, request it, I can wait a little.  |
| research_no_immediate | Even if you have data in your database, please check if the data are up-to-date. I can wait.  |

 **research_delivery_speed**
It's an indication of the time you accept to wait. The delay can change depending on your contract. 
| Value  | Meaning |
| ------------- | ------------- |
| normal| Few days |
| express | One day |
| flash | Few hours, less than a day  |


