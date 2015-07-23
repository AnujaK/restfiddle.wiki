### New Request

Click on **New Request** in the request tree column of RESTFiddle. 

![New Request Option](https://raw.githubusercontent.com/ranjan-rk/restfiddle/gh-pages/images/new_request_option.png)

Enter the request name, description and save to create a new request. The request gets created under the folder selected in request tree. If no folder has been selected, a new request will get saved at root level.

![New Request](https://raw.githubusercontent.com/ranjan-rk/restfiddle/gh-pages/images/new_request.png)

You can now start building this new request in the [Request Builder](https://github.com/ranjan-rk/restfiddle/wiki/Request-Builder#request-builder) section of RESTFiddle.

### Request Builder

Now you can easily craft any request, no matter how complicated it is. Request builder is the rightmost section of RESTFiddle. Enter the fields required to run a particular request, select its type and run it. The response gets populated in the bottom part of the request builder. Response is displayed in three tabs- body, header and asserts.

![Request Builder](https://raw.githubusercontent.com/ranjan-rk/restfiddle/gh-pages/images/request_builder.png)

### Query Param

You can add query params for any request by directly attaching them to url after question mark (?) symbol or by clicking on Add Query Param button and entering the key value.
Example: We can sort the results fetched by adding value 1 or -1 to specify an ascending or descending sort respectively. So append ?sort={name:1} to url or add sort as key and {name:1} as value in Query Param.

![Request Builder](https://raw.githubusercontent.com/ranjan-rk/restfiddle/gh-pages/images/queryParam_sort.png)

Example of getting paginated results: Append ?page=1&limit=2 to request url or add 2 query params as page and limit.

### Form Param

Form params can be added to a POST request. Click on Form tab of request and add key value pairs of form params to be added.

![Request Builder](https://raw.githubusercontent.com/ranjan-rk/restfiddle/gh-pages/images/formParam.png)