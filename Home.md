## Welcome to the GrooperCSS wiki!

This CSS was created as a means of rapidly changing the layout of Grooper Data Models by using the CSS class property of the Data Element as shown here.

![image](https://github.com/StevenRotelli/GrooperCSS/assets/95944145/bb93b7f1-013e-4104-83b1-5887cbf007f0#gh-light-mode-only)

You can get started by pasting the contents in the **Style Sheet** property of your DataModel. Alternatively you can now add resource files to Grooper, and add the Boilerplate.CSS to your Grooper project. as shown.

![image](https://github.com/StevenRotelli/GrooperCSS/assets/95944145/dfd86237-5b3f-46c5-80a6-faee5b0fa3fa)

Then the node can be referenced in the **Included Style Sheets** property of your DataModel.

![image](https://github.com/StevenRotelli/GrooperCSS/assets/95944145/18e338af-2b6f-4f3d-9952-fbec1e969606)

By default we start with a flex-row layout, and a nice border with some hover and focus colors.

![image](https://github.com/StevenRotelli/GrooperCSS/assets/95944145/afe801a1-7526-4d42-ad01-711fd470bd87)

Out of the box this CSS handles the following challanges for you:

### Caption Spacing 

This ensures elements don't fall on the same line as captions when nested, in sections

![image](https://github.com/StevenRotelli/GrooperCSS/assets/95944145/c119ad5b-f3fd-4292-96cd-15a53162fdbf)

### Nested Spaces

Sections and Tables will nest and space appropriately, and adjust the margin and padding. 

![image](https://github.com/StevenRotelli/GrooperCSS/assets/95944145/b155c094-0eaa-4006-a8ce-1b123668b8e9)


## Custom Classes
| Class Name | Functionality | Section |Table|Field|
|------------|---------------|---------|-----|-----|
|[Column](/StevenRotelli/GrooperCSS/wiki/Column)|Changes the layout to columns and stacks elements top to bottom|x|x||x|
|[Half](SteveRotelli/GrooperCSS/wiki/)|Makes an element half the size of it's parent cotainer||x|x|x|
|TwoThirds|Makes an element Two the size of it's parent cotainer||x|x|x|
|Third|Makes an element one third the size of it's parent cotainer||x|x|x|
|Quarter|Makes an element one fourth the size of it's parent cotainer||x|x|x|
|Fifth|Makes an element one fifth the size of it's parent cotainer||x|x|x|
|NoLabel|Make removes an elements caption or label||x|x|x|
|NoBorder|Removes the border padding an margin from and element||x|x| |
|Secure|Makes a field blur until the cursor is inside the field|| | |x|
|Banner|Makes a large, full width, and centered within it's container|| | |x|
|SoftError|Makes the errored state of the field use a soft yellow cholorscheme|| | |x|






