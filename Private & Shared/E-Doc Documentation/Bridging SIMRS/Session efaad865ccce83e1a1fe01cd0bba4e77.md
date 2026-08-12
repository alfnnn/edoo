# Session

Owner: fuadnur12
Tags: session, user login, user login data

### Configuration

`{`

`"external_link" : {`

`…`

`},`

```json
"session": true
```

`}`

### Data Sample

`{`

`“sample” : {`

```json
"user_session_data": {
    "user_id": 6,
    "fullname": "Farmagitechs",
    "username": "fgadmin",
    "group_name": "Admins"
}
```

`“external_link” : {`

`…`

`}`

`}`

---

### HTML File

### Script

`function init_doc(doc_id, data, operation){`

`…`

`var app = new Vue({`

`…`

`methods : {`

`…`

`}`

`})`

`}`

`function init_doc_add(data) {`

```jsx
bridgingUserSession(data);
```

`}`

`function init_doc_edit(data) {`

```jsx

```

`}`

```jsx
function bridgingUserSession(data) {
	  console.log(data.user_session_data);
}
```