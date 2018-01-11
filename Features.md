# BriteCore Mini-Project Features
_Note: project still in progress_


## Responsive Design

`@media` queries

`flexbox`

`< bootstrap >`

variable percentage `height`

All contribute to the resulting responsive design which is targeted to provide minimal desktop scrolling for most window sizes.  Further work can be done here to ensure even less scrolling with smaller window sizes.

**What I would have done differently**
<br>
Looking back on my progress thus far, **Sass** would have really come in handy and cut down on time (`$variables`!)
<br>
In addition to Sass, I'd go all the way and use **gulp.js**.
<br>

## Styling
I used simple `:hover` and defined `cursor: pointer` for certain elements aside from obvious buttons to ensure to user these are clickable.
I kept in mind the color scheme.

_certain elements are not styled/perfected for sake of time_

**What I would add**
<br>
I'd add subtle animations that are elegant and smooth upon user clicking, as well as for when the page loads.
Slight shadows to give more feeling of depth.
Fun pop-ups that give hints to help the user work.

<br>
<br>

## Javascript

### PLAIN
Plain javascript (app.js) is used for the following:
<br>
1.  'Cancel' clears out the form.  'Save' and 'Delete' buttons are set up to be used further.
2.  Clicking on an element with the class name 'test' (field type) will set the element that was clicked to an active state. (function: `fieldTypeSelected`

**To be added**<br>
1. 'Save' button will check if an input has a designated 'Field Group' selected and group the entire form into specified 'Field Group'.  This would require input from back-end.

2.  'Delete' will most likely be used on back-end to wipe out an existing input from the database - would confirm this.  It is a working button.

3.  The function `fieldTypeSelected` will also change the input name, type etc of 'Field Details' based on what ID (e.g. 'text') was selected. 

