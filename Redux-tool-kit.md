# React Redux Tutorial: Vanilla vs. Toolkit

## 1. Setting up the Logic (Reducers vs. Slices)

The biggest change is how we define state changes.

### Legacy Redux (The "Switch" Method)
In the old style, you had to manually check action types and strictly manage "immutability" (creating copies of data).

**Key characteristics:**
1.  Uses `switch` statements.
2.  **Must** use spread operators (`...state`) to copy data.
3.  Initial state and reducers are often defined separately.

```javascript
// Legacy Code
const initialCounterState = { value: 0 };

const appReducer = (state = initialCounterState, action) => {
    switch (action.type) {
        case 'increment':
            // ⚠️ PAIN POINT: Manual Immutability
            // You must copy the state object manually
            return {
                ...state,
                value: state.value + 1
            };
        default:
            return state;
    }
};
```

### Redux Toolkit (The "Slice" Method)
RTK introduces `createSlice`. It bundles the state, the reducers, and the actions all in one place.

**Key characteristics:**
1.  Uses an object map instead of `switch`.
2.  **Immer.js Integration:** You can "mutate" the state directly (`state.push`, `state.value++`). RTK handles the copying behind the scenes.
3.  Auto-generates Action Creators.

```javascript
// Modern Toolkit Code
const counterSlicer = createSlice({
    name: 'counter',
    initialState: 0, // Can be a primitive or an object
    reducers: {
        increment: (state, action) => {
            // ✅ BENEFIT: Direct Mutation
            // RTK converts this 'mutation' into a safe immutable update
            return state + 1; 
        }
    }
});
```

---

## 2. Managing Actions

### Legacy Redux
You had to write the action name string in the reducer *and* create a function to return that object. This caused a lot of boilerplate.

```javascript
// Legacy Code

// 1. You write the logic in the reducer (checking for 'increment')
// 2. You write the action creator manually:
const increment = () => {
    return({
      type: 'increment' // ⚠️ Danger: If you typo this string, nothing works
    })
}
```

### Redux Toolkit
When you create a slice, RTK automatically creates the actions for you.

```javascript
// Modern Toolkit Code

// RTK generates the action creator automatically based on the reducer name.
// It creates a type string like: "counter/increment"
export const { increment, decrement } = counterSlicer.actions;
```

---

## 3. Configuring the Store

### Legacy Redux
You had to manually combine your reducers and apply middleware (like Thunk or DevTools) separately.

```javascript
// Legacy Code
import { createStore, combineReducers } from "redux";

// 1. Manually combine reducers
const rootReducer = combineReducers({
    counter: appReducer,
    tasks: taskReducer
});

// 2. Create store (Middleware setup is complex here, though not shown)
const Store = createStore(rootReducer);
```

### Redux Toolkit
`configureStore` is a wrapper around `createStore`. It automatically combines your slices and sets up good defaults (Redux DevTools, Thunk middleware, and immutability checks).

```javascript
// Modern Toolkit Code
import { configureStore } from '@reduxjs/toolkit'

const store = configureStore({
    reducer: {
        // Automatically calls combineReducers behind the scenes
        counter: counterSlicer.reducer,
        task: taskSlicer.reducer
    }
})
```

---

## 4. Comparison Summary

| Feature | Legacy Redux | Redux Toolkit (Modern) |
| :--- | :--- | :--- |
| **Logic** | Switch Statements | Object of functions |
| **State Updates** | Must return new object (`...state`) | Can mutate directly (`state.push`) |
| **Actions** | Manually written functions | Auto-generated from Slice |
| **Setup** | `createStore` + `combineReducers` | `configureStore` |
| **Code Volume** | High (Boilerplate heavy) | Low (Concise) |

---

## 5. Using it in React (The Component)

Interestingly, the way you use Redux inside your React components (the View layer) is exactly the same for both versions if you use **React-Redux Hooks**.

Whether you defined your store with Legacy or Toolkit, the UI code looks like this:

```jsx
import React, { useState } from 'react';
// 1. Import hooks
import { useSelector, useDispatch } from 'react-redux';
// 2. Import the action (from whichever file you created)
import { saveTask } from './store'; 

const TaskComponent = () => {
    const [inputval, setInputVal] = useState("");
    
    // useDispatch allows us to send actions to the store
    const dispatch = useDispatch();
    
    // useSelector allows us to read data from the store
    const tasks = useSelector((state) => state.tasks); // or state.task based on store config

    return (
        <div>
            <input 
                value={inputval} 
                onChange={(e) => setInputVal(e.target.value)} 
            />
            
            {/* The Dispatch Logic */}
            <button onClick={() => {
                // This line works for BOTH Vanilla and Toolkit
                dispatch(saveTask(inputval));
            }}>
                Save
            </button>

            <ul>
                {tasks.map((t, index) => <li key={index}>{t}</li>)}
            </ul>
        </div>
    );
};
```

## Why should you learn Toolkit?

In your snippet for `taskSlicer`:
```javascript
saveTask: (state, action) => {
    state.push(action.payload)
}
```
This is the "Killer Feature". In Legacy Redux, `state.push` is forbidden because it mutates the array. You would have to write `return [...state, action.payload]`.

**Redux Toolkit allows you to write code that looks like standard mutable JavaScript, but produces safe, immutable Redux state.**