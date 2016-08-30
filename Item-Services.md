# Playing with Item Services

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
Right, you need to be authenticated in order to do CRUD operations on items. So, either you are welcome to read about [authentication in SSC](../Sitecore.SSC.EntityService.Example/wiki/Authentication) or you can do a following trick:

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

//TBD

### Remove item

//TBD

