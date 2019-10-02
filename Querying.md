> currently uses `callbacks` but may change to `promises` in the future

## Simple Querying *without Validation*

@param | type | example
---|---|---
url | `string`<br>`object` | `https://pro.jcink.net/index.php?showforum=1`<br>`{'showforum': 1}`
input | `object` | `{'name': '...', 'description': '...'}`

```js
/**
 * @param {string/object} url
 * @return {object} data
 */
api.ajax.get(url, function(data) {
    console.log(data);
});

/**
 * @param {string/object} url
 * @param {object} input
 * @return {object} data
 */
api.ajax.post(url, input, function(data) {
    console.log(data);
});
```

## Specific Querying *with Validation*

### Querying a ___Category___
@param | type | example
---|---|---
param | `object` | `{'id': 1}`

```js
/**
 * @param {object} param
 *      @param {number} id
 * @param {function} response 
 */
api.ajax.select.category(param, function(data) {
    console.log(data);
});
```

### Querying a ___Forum___

@param | type | example
---|---|---
param | `object` | `{'id': 1, 'sort_key': 'last_post', 'sort_by': 'Z-A', 'prune_day': '100', 'st': 0}`


@keys | type | required | available
---|---|---|:---
id | `number` | true | *none*
sort_key | `string` | false | last_post, title, starter_name, posts, views, start_date, last_poster_name
sort_by | `string` | false | `Z-A` / `A-Z` / `desc` / `asc`
prune_day | `number` | false | 1, 5, 7, 10, 15, 20, 25, 30, 60, 90, 100
st | `number` | false | *none*

```js
/**
 * @param {object} param 
 *      @param {number} id
 *      @param {string} sort_key
 *          ['last_post', 'title', 'starter_name', 'posts', 'views', 'start_date', 'last_poster_name']
 *      @param {string} sort_by
 *          ['Z-A', 'A-Z', 'desc', 'asc']
 *           Z-A = descending
 *           A-Z = ascending
 *      @param {number} prune_day
 *          [1, 5, 7, 10, 15, 20, 25, 30, 60, 90, 100]
 *            1 = today
 *            7 = this week
 *          100 = the beginning
 *      @param {number} st
 *          st = offset (used for pages)
 * @param {object} data
 */
api.ajax.select.forum(param, function(data) {
    console.log(data);
});
```

### Querying a ___Topic___

@param | type | example
---|---|---
param | `object` | `{'id': 1, 'view': 'getlastpost', 'st': 0}`


@keys | type | required | available
---|---|---|:---
id | `number` | true | *none*
view | `string` | false | getlastpost, getnewpost
st | `number` | false | *none*

```js
/**
 * @param {object} param
 *      @param {number} id
 *      @param {string} view
 *          ['getlastpost', 'getnewpost']
 *      @param {number} st
 *          st = offset (used for pages)
 * @param {function} response 
 */
api.ajax.select.topic(param, function(data) {
    console.log(data);
});
```