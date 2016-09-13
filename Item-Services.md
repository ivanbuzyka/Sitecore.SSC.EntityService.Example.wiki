# Playing with Item Services

**UPDATE**: at the time of writing of these wiki articles, the SSC documentation was finally published on doc website. 
Check out following articles related to Item Services:
* [Item Services] (https://doc.sitecore.net/sitecore_experience_platform/developing/developing_with_sitecore/sitecoreservicesclient/the_itemservice)
* [The RESTful API for the ItemService] (https://doc.sitecore.net/sitecore_experience_platform/developing/developing_with_sitecore/sitecoreservicesclient/the_restful_api_for_the_itemservice)
* [Using the Item Services from JavaScript] (https://doc.sitecore.net/sitecore_experience_platform/developing/developing_with_sitecore/sitecoreservicesclient/using_the_itemservice_from_javascript)

> **Note**: please be careful with JavaScripts, there are [some issues] (..\wiki\Authentication-cookie-sharing) related to authentication cookie sharing.


## The actions to do

### Get an item

1. Install a clean version of Sitecore 8.1.
1. Install [Postman](https://www.getpostman.com/) tool. We use that tool in order to test Item Services.
1. Change setting `<setting name="Sitecore.Services.AllowAnonymousUser" value="false" />` in `...\Website\App_Config\Include\Sitecore.Services.Client.config` file to have `value="true"`. We need that in order to skip authentication to test whether SSC works in general.
1. Do a following request using Postman:
    * GET `http://your-site-hostname/sitecore/api/ssc/item/110D559F-DEA5-42EA-9C1C-8A5DF7E70EF9`
    * Add `Content-Type: application/json` header to the request
1. See in response body the data from Home item in json format.

>**Note**: you can, of course, get an item by path, pass some parameters in order to get specific fields etc. For that take a look at the Sitecore official documentation.
> For example: getting ja-JP version of an item by path:
>
> `http://your-site-hostname/sitecore/api/ssc/item/?path=%2Fsitecore%2Fcontent%2Fhome&language=ja-JP`

### Get Item children

Do request of following URL: 

GET `http://your-site-hostname/sitecore/api/ssc/item/EB2E4FFD-2761-4653-B052-26A64D385227/children?includeStandardTemplateFields=False&database=master`

Try to guess what do all of those parameters in URL mean?

> **Note**: do not forget to add header `Content-Type: application/json`

### Update an item

Remember that Sitecore code is executed inside of current context user?  
Guess what?  
Right, you need to be authenticated in order to do CRUD operations on items. So, either you are welcome to read about [authentication in SSC](../wiki/Authentication) or you can do a following trick:

Update setting `<setting name="Sitecore.Services.AnonymousUser" value="sitecore\ServicesAPI" />` in the file `Sitecore.Services.Client.config` to have `value="sitecore\admin"`. So, your requests will arrive Sitecore server skipping authentication and beeing treated as ones that are coming from admin user.

>**One more important note**: of course skipping real authentication and exposing service for everybody to be automatically "logged-in" as "admin" is not recommended practice on production systems and should be used only for testing purposes.

The request should be created in such way:
* PATCH `http://your-site-hostname/sitecore/api/ssc/item/110D559F-DEA5-42EA-9C1C-8A5DF7E70EF9/?database=master&language=en`
* Add `Content-Type: application/json` header to the request
* Add request body. For example if you would like to update value of the field "title":

```json
{
    "Title": "new value"
}
```

You will get `204 No Content` as a response. That means the request was handled successfully.

### Add new item

Do the POST request to `https://your-site-hostname/sitecore/api/ssc/item/sitecore%2Fcontent?database=master`. Add of course `Content-Type: application/json` header to that request and following sample json to the request body:

```json
{
    "ItemName" : "TestItem1",
    "TemplateID" : "76036F5E-CBCE-46D1-AF0A-4143F9B557AA",
    "Title" : "Test title"
}
```

You will get `201 Created` as respinse and new item with name `TestItem1` is created under `sitecore/content` tree in `master` DB.

### Remove item

Do DELETE `http://your-site-hostname/sitecore/api/ssc/item/6CEE4462-D203-4283-B7FC-AA402ADABB7B?database=master` request (don't forget Content-Type!) with the guid of the item that you would like to remove.  
You'll get `201 No Content` as a response and item is removed.

### More actions to do

Check out new [SSC documentation](https://doc.sitecore.net/sitecore_experience_platform/developing/developing_with_sitecore/sitecoreservicesclient/the_restful_api_for_the_itemservice) and try more actions described there.

