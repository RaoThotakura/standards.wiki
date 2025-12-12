## React library

* ﻿React component names must always start with a capital letter, while HTML tags must be lowercase.
* ﻿﻿﻿A component can't return multiple JSX tags. You have to wrap them into a shared parent, like a < div›...«/div> or an empty «>...<> wrapper.
* ﻿﻿﻿Utilize the style attribute when your styles depend on JavaScript variables.
* ﻿﻿﻿When the else branch is not required, you can also use a shorter logical && syntax
* ﻿﻿﻿Utilize the map() function to transform an array of items into an array of possible html items
* ﻿﻿﻿For each item in a list, you should pass a string or a number that uniquely identifies that item among its siblings. * Usually, a key should be coming from your data, such as a database ID
* ﻿﻿﻿Do not call the event handler function: you only need to pass it down. React will call your event handler when the user clicks the button.
* ﻿﻿﻿To collect data from multiple children, or to have two child components communicate with each other, declare the shared state in their parent The parent component can pass that state back down to the children via props. * This keeps the child components in sync with each other and with their parent.
* ﻿﻿﻿callback functions must be engineer friendly and user defined that are semantic. Do not repeat the same callBack function names provided by
    1. ﻿﻿﻿For instance onSuccess, onError are already provided in react-query.
    2. ﻿If there is a case for high amount of logic when these callback are invoked, create a user defined name that is readable by all

### Events vs. Props naming convention
In React, it's conventional to use onSomething names for props which represent events and handleSomething for the function definitions which handle those events.

### Importance of keys
It's strongly recommended that you assign proper keys whenever you build dynamic lists.
If you don't have an appropriate key, you may want to consider restructuring your data so that you do.
If no key is specified, React will report an error and use the array index as a key by default.
Using the array index as a key is problematic when trying to re-order a list's items or inserting/removing list items.
Explicitly passing key={i) silences the error but has the same problems as array indices and is not recommended in most cases.
Keys do not need to be globally unique; they only need to be unique between components and their siblings.


### Component Design Approach
Adhere to SOLID principles: https://stackify.com/solid-design-principles/
use the same techniques for deciding if you should create a new function or object.
One such technique is the single responsibility principle, that is, a component should ideally only do one thing.
If it ends up growing, it should be decomposed into smaller subcomponents.
Figure out the absolute minimal representation of the state your application needs and compute everything else on-demand.
For example, if you're building a shopping list, you can store the items as an array in state.
If you want to also display the number of items in the list, don't store the number of items as another state value-instead, read the length of your array.

### Props vs. State variables
There are two types of "model" data in React: props and state. The two are very different:
Props are like arguments you pass to a function. They let a parent component pass data to a child component and customize its appearance.
For example, a Form can pass a color prop to a Button.
State is like a component's memory. It lets a component keep track of some information and change it in response to interactions.
For example, a Button might keep track of isHovered state.
Props and state are different, but they work together. A parent component will often keep some information in state (so that it can change it), and pass it down to child components as their props
React uses your keys to know what happened if you later insert, delete, or reorder the items

### SASS Styling
Named / default import of styles is not allowed in co microapps.

Allowed: import ' /App.scss':
Not Allowed: import styles from “./../App.module.scss":

### Mandated package versions.
The dependency versions are strictly adhered at a higher level. This is a required step for a variety of purposes.

* ﻿﻿﻿Dependency versions to be aligned with that of rxo-host-app/micro-app
* ﻿﻿﻿Accurate versions result in a successful build at the level of green build certification.
* ﻿﻿﻿Rules specified here Platform libraries and versions for a given MR/CR release must be adhered in order to avoid glitches during Jules build and normal development.
* ﻿﻿﻿As for webpack.config.js it is mirrored with that from rxo-host-app. please refer to Platform Webpack