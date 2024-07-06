Create a new user preference to your name (or system=true):
* Name: devops_code_search_script_CUSTOM_POSTFIX
* Description: Label which appears in the Search Page

Note: The custom postfix is unused except for ordering purposes

### Example: Search Tasks by Short Description
```javascript
(function (action, params, table, context) {

  if (action == 'config') {
    // config gets requested once you hit the Search Button (action + params are set)
    return {
      tables: ['task'], // a list of tables needs to be returned here
      // collect all required variables in the context object
      // this will be passed in the next call to this function when iterating over the tables
      // Note: You also need to store the 'term' in the context object!
      context: {
        term: params.term,
        fields: ['short_description'],
        scope: params.scope
      }
    };
  }
  else if (action == 'search') {
    // perform the actual search: the function will be called for every table previously returned via 'config'
    // (together with the context object)
    // params will be null in this case
    var taskGr = new GlideRecordSecure(table);
    // adding query dynamically (just for demonstration)
    context.fields.forEach(function(f) { taskGr.addQuery(f, context.term); });
    taskGr.query();

    var result = {
        tableLabel: taskGr.getLabel(),
        hits: []
    };
    // the util is used to generate the match data structure
    var util = new x_424426_devops.CodeSearchHandlerBase();

    while (taskGr.next()) {
      var matches = util.getMatches(taskGr, context.fields, context.term);
      if (matches.length) {
        result.hits.push({
          name: taskGr.getDisplayValue() || taskGr.getUniqueValue(),
          className: taskGr.getRecordClassName(),
          matches: matches,
          sysId: taskGr.getUniqueValue()
        });
      }
    }

    return result;
  }

})(action, params, table, context);
```