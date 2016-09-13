## Sitecore Services Client

SSC is `RESTful` interface to the Sitecore application that can be extended using Item Services. See new official Sitecore documentation on [doc.sitecore.net website] (https://doc.sitecore.net/sitecore_experience_platform/developing/developing_with_sitecore/sitecoreservicesclient/sitecoreservicesclient)

`SSC` has 2 parts:

1. [Item Services](../wiki/Item-Services)
1. [Entity Services](../wiki/Entity-Services)

Let's talk about them and see how we can try them from scratch on clean Sitecore instance.

You can get more information about [supporting CORS](../wiki/Supporting-CORS) and [Authentication](../wiki/Authentication). This information is not in the abovementioned official Sitecore documentation. Moreover, there are some issues related to authentication in Entity Services and [sharing authentication cookie](../wiki/Authentication-cookie-sharing) in subsequent requests, configuring to have [multiple origins](../wiki/Multiple-origins-for-CORS-requests).
