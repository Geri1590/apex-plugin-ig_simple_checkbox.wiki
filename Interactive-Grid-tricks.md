# Avoid double click to modify checkbox:
![Add dynamic action on mouse enter of ".ig-simple-checkbox-cell"](https://i.imgur.com/rtu379R.png)
![Add JS action focus() on this.triggeringElement](https://i.imgur.com/8SGJVNt.png)

# Grid in "always edit" mode:
* In IG "Javascript Inicialization code":
`function(config) {
  var $ = apex.jQuery,
      toolbarData = $.apex.interactiveGrid.copyDefaultToolbar();

  /* el grid es siempre editable */
  toolbarData.toolbarRemove("edit");    // remove edit button
  config.toolbarData = toolbarData;
  return config;
}`

* On page load:
`apex.region("GRID_REGION_ID").widget().interactiveGrid("getActions").set("edit", true);`
