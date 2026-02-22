# Learn Redux in 10 Minutes (No React Required, Absolute Beginner Friendly)
> This guide is intentionally written to be stress-free, easy to follow, and requires zero prior experience with build tools, npm, or React. We will build a working counter app to understand every core Redux concept, so you can easily use React Redux for your projects later.

If you are planning to learn React Redux, the #1 mistake most new developers make is trying to learn Redux and React at the same time.
Redux is a standalone state management library: it works with any frontend framework, or even plain vanilla Javascript like we will use in this tutorial. Once you understand how plain Redux works, React Redux will feel extremely simple, as all core concepts are exactly the same.


---

## 📋 Core Redux Concepts
Forget complicated official definitions, we explain every concept using our counter example:
| Concept | What it does |
|---------|--------------|
| 🗄️ **Store** | Your single, central storage for all data/state of your entire app. For our counter, it stores the current count number. For a real app, it can store user login data, shopping cart items, theme settings and more. |
| 📖 `getState()` | A built-in method to read the current data saved inside the store. |
| 📤 `dispatch()` | You never edit store data directly. If you want to update data, you use dispatch to send an **Action** to the store. |
| ✅ **Action** | A simple object that describes what change you want to make. It always has a `type` field to name the change, e.g. `{type: 'increment'}` |
| ⚙️ **Reducer** | A function that contains all your update logic. It runs automatically every time you dispatch an action. It takes the old state and the action as input, and returns the brand new updated state. |
| 📩 `subscribe()` | Lets you run code automatically *every time the state in the store changes*. We use this to update the count displayed on our page. |


---

## 🛠️ Project: Simple Increment / Decrement Counter
We do not need any installations or build tools. You can run this code directly in your browser.

### Step 1: HTML File (`index.html`)
First create an `index.html` file with the code below. We have 2 buttons, a place to display the count, and we load Redux directly from a CDN so we do not need to install anything.
```html
<!DOCTYPE html>
<body>
    <div style="display: flex; justify-content: center; height: 100vh; align-items: center;">
        <button id="decrement">Decrement</button>
        <p id="value" style="font-size: xx-large ;"></p>
        <button id="increment">Increment</button>
    </div>
    <script src="https://unpkg.com/redux@4.2.1/dist/redux.min.js"></script>
    <script src="script.js"></script>
</body>
</html>
```

### Step 2: Javascript File (`script.js`)
Create a file named `script.js` in the same folder as your HTML file. We explain every single line of code below:


---
#### Line by Line Code Explanation

---
```js
const { createStore } = Redux
```
> We import the `createStore` utility function from the Redux library, we will use this to create our Redux store.

```js
const initial_state = {
    value : 0
}
```
> This is the default starting value of our store when the page first loads. We want our counter to start at 0.

```js
const appReducer = (prevState = initial_state, action) =>{
    switch(action.type){
        case 'increment':
            return({
                ...prevState,
                value: prevState.value+1
            })
        case 'decrement':
            return({
                ...prevState,
                value: prevState.value-1
            })
        default:
            return prevState
    }
}
```
> This is our reducer function, it holds all logic for updating our store:
> 1. We set the default value of the `prevState` parameter to `initial_state`, so it uses our starting value when the store is first created.
> 2. We use a switch statement to check what type of action we received from dispatch.
> 3. The `...prevState` syntax (called the spread operator) copies all existing values from the old state. For this small counter we only have one value, but for larger states this ensures you do not accidentally delete other state properties when you update one.
> 4. For an `increment` action we return new state with the count increased by 1
> 5. For a `decrement` action we return new state with the count decreased by 1
> 6. If we receive an action we do not recognize, we return the existing state with no changes.

```js
const value = document.getElementById('value')
```
> We select the HTML paragraph element where we will display our current count to the user.

```js
const store = createStore(appReducer)
```
> We create our Redux store, and pass our reducer to it. The store will now automatically use our reducer for every action we dispatch.

```js
store.subscribe(()=>{
    value.innerHTML=store.getState().value 
})
```
> We add a subscription to the store. **This code will run automatically, every single time the state in the store is updated.**
> Inside the subscription we use `store.getState()` to read the latest count value, and update it on the page.

```js
const increment_btn = document.getElementById('increment')
const decrement_btn = document.getElementById('decrement')
```
> We select our two buttons from the HTML.

```js
decrement_btn.addEventListener('click',()=>{
    store.dispatch({
        type:'decrement'
    }) 
})
```
> When the user clicks the Decrement button, we dispatch an action of type `decrement` to the store.

```js
increment_btn.addEventListener('click',()=>{
    store.dispatch({
        type:'increment'
    })
})
```
> When the user clicks the Increment button, we dispatch an action of type `increment` to the store.


---

## 🧠 The Entire Redux Flow (Step by Step)
This is the exact flow you will use for every Redux update, no matter how complex your app is:
```
1. User clicks the Increment button
2. We dispatch an action: { type: 'increment' }
3. The action is sent to the reducer function
4. Reducer calculates the new state: count increases by 1
5. The store saves the new updated state
6. All subscribed functions run automatically
7. The latest count is updated and shown to the user on the page
```


---

## Why use Redux?
1. All your app data is stored in one single central location, you never have to pass data between multiple layers of components
2. All updates follow the exact same predictable flow, making bugs very easy to debug
3. Only the parts of your UI that subscribed to changes get updated, you do not need to re-render your entire app for small changes
4. It has very minimal unexpected side effects compared to other state management solutions.

