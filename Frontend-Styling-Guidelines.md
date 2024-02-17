# Frontend Styling Guidelines
_Last updated: Feb 17th 2024_

### General

***
Welcome to the UI Style Guide for WaterWho! This guide serves as a reference for developers and designers to ensure consistency and adherence to best practices in UI design. We utilize Bootstrap framework to expedite development and maintain a cohesive visual identity throughout our project.
### General Conventions
***
* Font family: "Jost", sans serif 
* Primary colour: #437FC5
* Secondary colour: #67A3EB

### Colour Palette & CSS Variables
***
**Using A Colour:**
* Our `CSS variables` for colours used throughout the app are stored in `global.css`. There are `no raw hex codes` in any other SCSS/CSS files.
* When you need a specific colour, `please check global.css` to first see if there is already a variable declared that also suits your purposes. 
* If that hex code `has not been defined yet`, or the previous variables are for a different component, then you can `define a new variable` in `global.css` with the associated HEX value


**Changing A Colour:**
* Identify which colour needs to be changed in `global.css` 
* NOTE: use the `find` function in VSCODE to find any occurrences of that variable, and make sure your colour change applies to `all instances`

### Styling Classes
***
* Use bootstrap inline styling where-ever possible. For example, use `p-4` inline in the .jsx file instead of `padding: 4em` inside the scss file. However, you may need to have some classes in .scss because you will likely need to override bootstrap's default styling with our custom styles.
* Each component should generally have its own corresponding .scss file, in the `same folder`
* Review bootstrap documentation to see if a specific inline styling can be applied: https://getbootstrap.com/docs/5.3/getting-started/introduction/ 
 
### Dynamic Sizing & Breakpoints
***
* Generally, try to use `em` instead of `px` so that content dynamically resizes on all screensizes 
* Use `inspect` -> `dimensions: responsive` to check on other screensizes before pushing code
* Currently, test dynamic sizing for `> 520px` as we are not yet built for mobile devices
* Breakpoints & media queries: coming soon

### Following Figma
***
* Please try to adhere to Figma as closely as possible: https://www.figma.com/file/GdjzuIDv6gOH1flBQycwse/WaterWho%3F?type=design&node-id=214-188&mode=design&t=8bYbHLAmWG3q8ls5-0
* Note: Figma css properties tab shows `ABSOLUTE` positioning and sizing. Do not copy paste those styles in, as we need styling to be dynamic.  However, colours (hex codes) and relative sizing should still follow Figma design

### In the future:
***
Please be mindful that these are features we want in the future, so structure the code accordingly!
* Media queries & breakpoints, especially for `mobile view` and `small screen sizes`
* Dark theme/seasonal themes

