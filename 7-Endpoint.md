## Endpoints
###  **/advert/add**

<b>POST</b> a json object in body
Json structure:
```
"orderID": <UUID>,
"video":[{"interest":<interest>,
"length":<Integer>,"url":<URL>}],
"Startdate: <ISO>,
"Enddate: <ISO>
```
Respons:
  * Status **201** and List of video ID to the user
  * Status **400** if Json format is incorrect or no video is added
  * tatus **500** if something went wrong inside the server

###  **/advert/delete**

**GET** parameter id that deletes the video
Params:
``` id: <videoId> ```
Respons:
 * Status **204** and video is deleted.
 * Status **500** if error is internal server error.
 ###  **/order/add** 

**POST** a json object in body
Json structure: 
```
{
"user":<email>,
"credits":<Integer>,
"video":[{"interest":<interest>,
"length":<Integer>,"url":<URL>}],
 "Startdate":<Date ISO>,
 "Enddate":<Date ISO>
}
```
Responds:
  * Status **201** and an order id if done!
  * Status **400** if Json format is incorrect or no video is added
  * Status **401** if your token is expired or not autherized for the application. See response message!
  * Status **500** if something went wrong inside the server

### **/order/history**

**GET** parameter id that 
  request parameter :
  ``` username: <userName>```
  Rsponds:
  * Status **200** if a history is found and returns a list of orders.
  * Status **400** if the userName is null.
  * Status **404** if no user is found
  * Status **500** if something went wrong inside the server

###  **/order/intrests**

**GET** No param
Responds
* Status **200** with a list of interests with structure `{id,string}`
* Status **404** if no interests are found