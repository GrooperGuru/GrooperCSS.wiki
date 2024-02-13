This CSS was created as a means of rapidly changing the layout of Grooper Data Models by using the **CSS Class** property as shown below

<img src="https://github.com/StevenRotelli/GrooperCSS/assets/95944145/bb93b7f1-013e-4104-83b1-5887cbf007f0" width=50%/>

It also starts you off with coloring, hover and click effects, and layout that automatically takes the full width of the DataPanel. 
Every major component such as captions, page navigators, inputs have been given a flex-order, for dynamic reording.

## Usage

You can get started by pasting the contents of the [Boilerplate.css](https://github.com/StevenRotelli/GrooperCSS/archive/refs/tags/v1.0.0.zip) in the **Style Sheet** property of your DataModel. Alternatively you can now add resource files to Grooper, and add the [Boilerplate.css](https://github.com/StevenRotelli/GrooperCSS/archive/refs/tags/v1.0.0.zip) to your Grooper project. as shown.

<img src="https://github.com/StevenRotelli/GrooperCSS/assets/95944145/dfd86237-5b3f-46c5-80a6-faee5b0fa3fa" width=25%/>

Then, this node can be referenced in the **Included Style Sheets** property of your DataModel.

<img src="https://github.com/StevenRotelli/GrooperCSS/assets/95944145/18e338af-2b6f-4f3d-9952-fbec1e969606" width=50%/>

---

## Preview

By default we start with a flex-row layout, and a nice border with some hover and focus colors.

<img src="https://github.com/StevenRotelli/GrooperCSS/assets/95944145/afe801a1-7526-4d42-ad01-711fd470bd87" width=75%/>

Out of the box this CSS handles the following challanges for you:

### Caption Spacing

This ensures elements don't fall on the same line as captions when nested, in sections.

<img src="https://github.com/StevenRotelli/GrooperCSS/assets/95944145/c119ad5b-f3fd-4292-96cd-15a53162fdbf" width=50%/>

### Nested Spaces

Sections and Tables will nest and space appropriately, and adjust the margin and padding.

<img src="https://github.com/StevenRotelli/GrooperCSS/assets/95944145/b155c094-0eaa-4006-a8ce-1b123668b8e9" width=75%/>

## Custom Classes

### Special

| Class Name | Functionality | DataModel | Section |Table|Field|
|------------|---------------|-----------|---------|-----|-----|
|[Column](/StevenRotelli/GrooperCSS/wiki/Column)|Changes layout to columns and stacks elements vertically.|✅|✅| |✅|
|[NoLabel](/StevenRotelli/GrooperCSS/wiki/NoLabel)|Make removes an elements caption or label||✅|✅|✅|
|[NoBorder](/StevenRotelli/GrooperCSS/wiki/NoBorder)|Removes the border padding an margin from and element| |✅|✅| |
|[Secure](/StevenRotelli/GrooperCSS/wiki/Secure)|Makes a field blur until the cursor is inside the field| | | |✅|
|[Banner](/StevenRotelli/GrooperCSS/wiki/Banner)|Makes a large, full width, and centered within it's container| | | |✅|
|[SoftError](/StevenRotelli/GrooperCSS/wiki/SoftError)|Makes the errored state of the field use a soft yellow cholorscheme| | | |✅|
|[AutoSize](/StevenRotelli/GrooperCSS/wiki/AutoSize)|Makes any scrollable elements grow vertically| | |✅| |
|[Shy](/StevenRotelli/GrooperCSS/wiki/Shy)|**Column Only!** field label and input are as far away as possible| | | |✅|
### Size Classes

| Class Name | Functionality | DataModel | Section |Table|Field|
|------------|---------------|-----------|---------|-----|-----|
|Half|Makes an element half the size of it's parent cotainer| |✅|✅|✅|
|OneThird|Makes an element one third the size of it's parent cotainer| |✅|✅|✅|
|TwoThirds|Makes an element Two the size of it's parent cotainer| |✅|✅|✅|
|OneFourth|Makes an element one fourth the size of it's parent cotainer| |✅|✅|✅|
|ThreeFourths|Makes an element one fourth the size of it's parent cotainer| |✅|✅|✅|
|OneFifth|Makes an element one fifth the size of it's parent cotainer| |✅|✅|✅|
|TwoFifths|Makes an element two fifths the size of it's parent cotainer| |✅|✅|✅|
|ThreeFifths|Makes an element three fifths the size of it's parent cotainer| |✅|✅|✅|
|FourFifths|Makes an element three fifths the size of it's parent cotainer| |✅|✅|✅|

