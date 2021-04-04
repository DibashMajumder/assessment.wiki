# React Component Code Review

## Introduction

Based on the code below answer the following queries:
1. **Explain what does the simple `List` component does**.  
 List component is rendering a list of item which is an array of object with text property and rendering SingleListItem component which in turn is rendering object text property in `<li>` and based on if `<li>` is selected or not the background color is changed.
2. **What problems / warnings is there with code?**  
There are few problems with the given code as mentioned below:
*   Instead of arrayOf and shape, components were using array and shapeOf respectively from prop-type.
*   Destructuring was wrong in useState, as the first value of the tuple should be state variable and second value should method to change state variable value.
*   `isSelected` in `SingleListItem` component is being checked for both list items instead of which is clicked, which has to be changed.
*   `onClickHandler` in `SingleListItem` is being called right away instead of passing as a reference.
*   key is missing `List` component for each `SingleListItem` component, which is required to track each list item
*   Modularity and atomicity is missing in code.

3. **Please fix and optimize the component as much as you can think of considering best practices.**   
Refactored code has been pushed
