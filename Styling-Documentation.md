<br/>
<img src="https://github.com/jaxcksn/ttugdsc/blob/main/src/assets/images/lockup-gdsc.svg" width=70%>
<br/>

# Responsive Web Design
Modern websites display a behavior known as responsiveness, which means that it dynamically changes it appearance based on the size of the device viewing it. To accomplish this, web developers use what we call **breakpoints**, which are set screen widths that page design will change at.

There are 3 main breakpoints in use for this website:
1. The Small Breakpoint (SM) - This is mainly mobile devices.
2. The Medium Breakpoint (MD) - This is usually tablets.
3. The Large Breakpoint (LG) - This is laptops, and everything larger.

The recommended way to design responsive websites to use a 'mobile first' approach. Which means designing your site for the small breakpoint, and then scaling it up for larger screens.

# CSS Utility Classes
### Fluid Grid Utility Classes
#### `container` 
The required wrapping element for the CSS grid, should be the first element in the body of the page.
If you want to have the container take the full width of the page, you can use `container-full` instead.
#### `row`
This is the child of a `container` element. It is split into 12 columns.

