# Playing with Item Services

## The actions to do

### Get an item

1. Install a clean version of Sitecore 8.1.
1. Install [Postman](https://www.getpostman.com/) tool. We use that tool in order to test Item Services.
1. Change setting `<setting name="Sitecore.Services.AllowAnonymousUser" value="false" />` to have `value="false"`. We need that in order to skip authentication to test whether SSC works in general.
1. Do a following request using Postman:
    * GET `http://your-site-hostname/sitecore/api/ssc/item/110D559F-DEA5-42EA-9C1C-8A5DF7E70EF9`
    * Add `Content-Type: application/json` header to the request
1. See in response body the data from Home item in json format.
