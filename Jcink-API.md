## Querying

> currently uses `callbacks` but may change to `promises` in the future

**Simple Querying** *without Validation*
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

**Specific Querying** *with Validation*
```js
/**
 * @param {object} param
 *      @param {number} id
 * @param {function} response 
 */
api.ajax.select.category(param, function(data) {
    console.log(data);
});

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

//...
api.ajax.select.member(param, function(data) {
    console.log(data);
});
```