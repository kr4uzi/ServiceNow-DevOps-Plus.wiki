All DevOps+ features need to be enabled per-user via _DevOps+ > Preferences_.

<img width="1248" alt="image" src="https://github.com/kr4uzi/ServiceNow-DevOps-Plus/assets/5402583/5b7e6b3e-0897-4ee9-9506-83705689d8cb">

## Show Hidden Metadata
This feature has been added because some OOTB forms lack certain fields which are crucial to foresee consequences when modifying certain records.\
For example several application files lack the "Application" (sys_scope) field. This might leave you under the impression that you're currently modifying a data record while in fact you will unknowingly pollute your Update Set.\
The behavior of this feature can be controlled via the property _x_424426_devops.hidden_metadata_.\
<img width="1139" alt="image" src="https://github.com/kr4uzi/ServiceNow-DevOps-Plus/assets/5402583/cc0fba93-030d-4142-abac-c6f6e7fdcc20">

## Context Menu
This feature is the heart of DevOps+, it allows you to customize the OOTB Context Menu on form headers + elements and filter breadcrumbs (on lists).\
Note: On lists (header + cells), the context menu can already be customized for years.

<img width="662" alt="image" src="https://github.com/kr4uzi/ServiceNow-DevOps-Plus/assets/5402583/10170cb4-5f82-4845-aac3-0094860937cd">

### Form Header
The following actions can be performed on all forms via ☰ > DevOps+ ("Additional Actions"):
* sys.scripts: Opens the current record as a pre-formatted script you can perform script-based record updates
* /nav_to: Reopens the current page with using the nav_to URL-prefix so that the instance header is shown
* filter (sys_id): Shows the current record opened in a list view (filtered by the record's Sys ID)
* references: Shows all records directly referencing the current record (use Code Search) for a deep search
* translated: Submenu which shows all enabled languages to preview the current record in the selected language

### Form Elements
<img width="475" alt="image" src="https://github.com/kr4uzi/ServiceNow-DevOps-Plus/assets/5402583/7c6ea3b7-9fc8-4416-bbed-e754322c2eb9">\
* sys.scripts: Opens the current record as a pre-formatted script you can perform script-based record updates.\
<img width="512" alt="image" src="https://github.com/kr4uzi/ServiceNow-DevOps-Plus/assets/5402583/c32e3974-a424-43c8-b265-f414ff0dc867">\
* filter: Filters the current table for all records matching the current field and value (think of it as a "Show Matching" but for forms)\
<img width="512" alt="image" src="https://github.com/kr4uzi/ServiceNow-DevOps-Plus/assets/5402583/0f69a71e-ff49-49a5-8e72-f74a194b5506">\
* get: Copies the fields value to the clipboard (use case: get the value of a reference field without "Show XML")
* set: Opens a prompt to change the fields value (use case: edit read-only fields as admin)
* path: Copies the (potentially) dot-walked column_value of the current element
* open: Opens the current reference (or list) (use case: readonly_clickthrough is not enabled and the field is readonly)\
<img width="512" alt="image" src="https://github.com/kr4uzi/ServiceNow-DevOps-Plus/assets/5402583/b38f2eed-6239-422a-bcba-20e69432ecd7">\
* translations: Shown on every translate-able field for creating or fine-tuning field translations\
<img width="768" alt="image" src="https://github.com/kr4uzi/ServiceNow-DevOps-Plus/assets/5402583/79970740-56ff-4137-a3bd-6ae545afd728">


### Breadcrumbs
* sys.scripts: Opens a Background Screen Window with a script pre-formatted of the current filter (GlideRecord or GlideAggregate and using addQuery/addOrCondition)
* setFilter: Opens simple prompt containing the encoded query for the user to modify

### List Header
* /nav_to: same logic as form
* translated: same logic as form
