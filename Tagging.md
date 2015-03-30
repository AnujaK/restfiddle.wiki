You can categorize your requests and fetch them easily. Click on plus symbol against Tags in left nav. 

![Create Tag Option](https://raw.githubusercontent.com/ranjan-rk/restfiddle/gh-pages/images/create_tag_option.png)

Create a new tag by entering name and description in modal.

![Create Tag](https://raw.githubusercontent.com/ranjan-rk/restfiddle/gh-pages/images/create_tag.png)

###Tag APIs

**Assigning selected tags to a node**

```
POST http://localhost:8080/api/nodes/{nodeId}/tags

[ {
"id" : "{tagId1}"
},
{
"id" : "{tagId2}"
}]
```

