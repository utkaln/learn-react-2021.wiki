## Useful Data Links
[[Useful-Resource-Links]]

## Nested Components
- It is a good idea to breakdown the complex structure to independent variables and use them as components to render HTML. Example below
```jsx
const root = ReactDOM.createRoot(document.getElementById('root'));

// Experimental code
const Person = () => <h2>Utkal Nayak</h2>;
const Message = () => <h3>Sparks, Maryland</h3>
root.render(
  <React.StrictMode>
    <App />
    <Person/>
    <Message/>

    
  </React.StrictMode>
);
```

## Deconstruct Props

```jsx
const Member = (props) => {
  // deconstruct the props into smaller variables
  const {memName, memImageSrc, lastActive} = props.memData;
  return <article className='member'>
    <h2>
    {memName}
    </h2>
    <section><img src= {memImageSrc} alt=''/></section>
    <section><h4><section>Last Active on: {lastActive}</section></h4></section>
  </article>
};
```

## Children props
- Children props is additional way to inject additional info to the prop object through the body 
- Instead of self closing the function body, add text inside the body such as `<Member> Text </Member>`

```jsx
<Member memData={memberData[1]}>
          Lorem ipsum dolor sit amet consectetur adipisicing elit. Tempora qui vitae magnam aperiam unde animi harum laboriosam atque? Possimus, eius.
</Member>
```
- Inside the function access this text using keyword `children` as a input param
```jsx
const Member = (props) => {
  // deconstruct the props into smaller variables
  const {memName, memImageSrc, lastActive} = props.memData;
  return <article className='member'>
    <h2>
    {memName}
    </h2>
    <h4>{props.children}</h4>
    <section><img src= {memImageSrc} alt=''/></section>
    <section><h4><section>Last Active on: {lastActive}</section></h4></section>
  </article>
};
```

## Iterate over a list using Map
- Commonly used approach to render list of objects is by using JavaScript Maps
```jsx
function MemberList() {
  return (
    <section className='memberlist'>
      {
        memberData.map(member => {
          return <Member memData={member}/>
        })
      }
    </section>
  );
}

```

- It is important that when iterating over a list a unique key is sent into each item so that react component can keep track of individual items. Usually this unique id is fetched from DB and is used in the following way.

```jsx
{
    memId: 6,
    memName: 'Utkal Nayak, Sparks, Maryland',
    lastActive: 'October, 2022',
    memImageSrc: 'https://cdn5-ss3.sharpschool.com/UserFiles/Servers/Server_3705853/Templates/logo-hereford-ms.png'
}

function MemberList() {
  return (
    <section className='memberlist'>
      {
        memberData.map(member => {
          return <Member key={member.memId} memData={member}/>
        })
      }
    </section>
  );
}

```

## Spread Operator
- Another alternate way to decompose the object that is to be sent as parameters into a JS function is using spread (...) operator. This automatically deconstructs the object to individual variables. Example:
```jsx
function MemberList() {
  return (
    <section className='memberlist'>
      {
        memberData.map(member => {
          return <Member key={member.memId} {...member}/>
        })
      }
    </section>
  );
}

const Member = (props) => {
  // deconstruct the props into smaller variables
  const {memName, memImageSrc, lastActive} = props;
  return <article className='member'>
    <h2>
    {memName}
    </h2>
    <section><img src= {memImageSrc} alt=''/></section>
    <section><h4><section>Last Active on: {lastActive}</section></h4></section>
  </article>
};
```

## React Events
- Various events that can be attached to different page items 
- Detailed Info [Synthetic Events](https://reactjs.org/docs/events.html)
- Interesting to remember is not to invoke the function call, rather just bind using arrow function when invoking a function from an event in the page. Example:
**Correct Implementation** : This will invoke clickHander function only when button is clicked
```jsx
<button type='button' onClick={()=> clickHandler(lastActive)}>Active On</button>
```

**Incorrect Implementation** : This will invoke clickHander function on page load
```jsx
<button type='button' onClick={clickHandler(lastActive)}>Active On</button>
```

- Additionally all the events and the event that triggered can be captured in the following way:
  - Invoke the method without any param
  ```jsx
  <button type='button' onClick={clickHandler}>Active On</button>
  ```
  - Capture the event from event handler `e`
  ```jsx
  function clickHandler (e) {
   console.log('Event Details: ', e ); 
   console.log('***** Event target : ', e.target);
  };
  ```
----------------------------
# Advanced Topics - Hooks
- Hooks start with keyword *use*. For example *useState* 
- All function names must start with upper case to be used as hooks
- Hook reference must be inside the function
- Hook can not be called conditionally

## Persistence using useState
- Though `props` helps propagate the variable into react component, the value does not persist any modification. Hence state is useful, this is achieved by using `useState`. It is referred to in the import statement such as `import {useState} from 'react'` or directly invoke as : `React.useState()`
- useState always returns an array with first item as `default value` and the second one returned is the `function handler`
```jsx
const [text, setText] = useState('Sample Text');
```
- FUll example:
```jsx
const UseStateExample = () => {
  const [text, setText] = useState('Sample Text');
  
  const handleClick = () => {
    if(text === 'Updated Text') {
      setText('Original Text');
    } else {
      setText('Updated Text');
    }
    
  };

  return (
    <React.Fragment>
    <h2>{text}</h2>
    <button className='btn' onClick={handleClick}> Change Title </button>
    </React.Fragment>
  );
};
```

## How to update partial object value in useState
- To update few elements of an object, use the following syntax to update object without having to copy to a new object
```jsx
setMember({ ...memberObj, memName: "New Name" });
```

## Example of a Simple Counter using useState
```jsx
const UseStateCounter = () => {
  const [counterValue, setCounterValue] = useState(0);
  return (
    <>
      <h2>Counter</h2>
      <h1>{counterValue}</h1>
      <button className="btn" onClick={() => setCounterValue(counterValue - 1)}>
        Down
      </button>
      <button className="btn" onClick={() => setCounterValue(0)}>
        Reset
      </button>
      <button className="btn" onClick={() => setCounterValue(counterValue + 1)}>
        Up
      </button>
    </>
  );
};
```

## Async Counter with useState
- In the previous problem, it works only synchronously. Hence if multiple events arrive at one time, only the original value gets updated. Such as multiple clicks arriving at once. 
- Using Async approach this can be solved in the following way
- This is generally a good approach to think in terms of dealing with variable using functions
- The value 2000 is to induce an delay of 2 second to make the delay obvious

```jsx
const increaseCounter = () => {
    setTimeout(() => {
      setCounterValue((prevState) => {
        return prevState + 1;
      });
    }, 2000);
};
```

## useEffects - Always invoked with every render
- This can be used to compute something with every render
- Remember that no hooks can be placed inside condition, hence ideal way to address this issue is to place conditional statements inside block of `useState` or `useEffect`
- Basic Usage:
```jsx
useEffect(() => {
  if (counterValue > 0) {
    document.title = `New Messages (${counterValue})`;
  }
});
```
## useEffects - With Dependency
- **Type 1**: `useEffect` method can accept a second parameter to indicate dependency
- With no dependency provided it runs with every render
- **Type 2** **Important**: Sending an **empty** array [] will let the method `useEffect` be invoked only once with initial render
- **Type 3** : By providing any element name in the dependency list will make it run only when the value of that element changes. Example use:

```jsx
useEffect(() => {
  if (counterValue > 0) {
    document.title = `New Messages (${counterValue})`;
  }
},[counterValue]);
```

## useEffects - Remember to Cleanup
- It is a good habit to clean up in case any new listener or effect is added using `useEffect`. This will reduce resource usage
- This can be done by using the return clause of `useEffect` method to return a function. Any function described in the return statement is executed at the end of `useEffect` method invocation

```jsx
useEffect(() => {
  if (counterValue > 0) {
    document.title = `New Messages (${counterValue})`;
  }
  return (() => {
    // do something after completing useEffect
  });
});
```

## useEffect, useState - Conditional
[Conditional useEffect Example](https://github.com/utkaln/learn-react-2021/blob/main/hello-world-utkal/src/useEffectConditional.js)

## useState with Operators
- Conditional operations can be done effectively using short circuit concepts of JS
- Use OR operator `||` where if the first statement is false then second one executes
- Use AND operator `&&` where both statements need to be present
- Remember an empty string variable returns value as false, or as in react world it is called falsy
- Use Ternary operator in the following way: `{checkVarValue ? 'Value if True' : 'Value if False'}`

-------------------

## Forms
- Forms are similar to that of html forms that accept input control and submits the page
- To stop from default submission use `event.preventDefault()` inside the `handleSubmit` function
- Form can be submitted using either `onSubmit` on `<form>` element OR it can be handled by `onClick` function of the button
- Example of how a typical form control looks like:
```jsx
 return (
    <>
      <article>
        <form className="form" onSubmit={handleSubmit}>
          <div className="form-control">
            <label htmlFor="loginTxt"> Log In: </label>
            <input type="text" id="loginTxt" name="loginTxt" />
          </div>
          <div className="form-control">
            <label htmlFor="email">Email: </label>
            <input type="email" id="email" name="email" />
          </div>
          <div>
            <button type="submit">Login</button>
          </div>
        </form>
      </article>
    </>
  );
```
- Fully developed form example [here](https://github.com/utkaln/learn-react-2021/blob/main/hello-world-utkal/src/FormsBasics.js)

- The above example can be further optimized by dynamically setting the input fields and its values to `useState` and `useEffect` by using Dynamic property of ES6. Example:
```jsx
const handleUserInput = (event) => {
  const inputName = event.target.name;
  const inputVal = event.target.value;
  setUser({ ...user, [inputName]: inputVal });
};

const handleSubmit = (event) => {
  event.preventDefault();
  if (user.loginTxt && user.email && user.location) {
    setUsers([...users, user]);
    setUser({ loginTxt: "", email: "", location: "" });
  }
};
```
- Full example of multiple input field values [code](https://github.com/utkaln/learn-react-2021/blob/main/hello-world-utkal/src/FormsMultiInput.js) 

## useRef - For managing values in DOM object
- `useState` returns 2 properties or an array. One is the value or state and the other is the function to update the state. In contrast, `useRef` returns only one value which is the actual data stored. When the reference value is changed, it is updated without the need to refresh or re-render (source - dev.to)
- Consider this as an alternative to useState 

## useReducer - for complicated useState cases and more
- `useReducer` returns an array that holds the current state value and a dispatch function to which you can pass an action and later invoke it. While this is similar to the pattern Redux uses, there are a few differences. For example, the useReducer function is tightly coupled to a specific reducer.
- This is helpful when there are lot more variables and complex interactions are required to be persisted
- Further to move the reducer specific conditional handling, it is a good idea to have a separate file from the App. [Example Here](https://github.com/utkaln/learn-react-2021/blob/main/hello-world-utkal/src/reducer.js). This can be invoked from the App by referring to `dispatch` method of the reducer, as shown below:
```jsx
const [state, dispatch] = useReducer(reducer, defaultState);
// function to handle submission of form
const handleSubmit = (event) => {
  event.preventDefault();
  if (inputTxt) {
    const newMember = {
      id: new Date().getTime().toString(),
      memName: inputTxt,
    };
    // dispatch is the name of the function, type is the object
    dispatch({ type: "ADD_MEMBER", payload: newMember });
    setInputTxt("");
  } else {
    dispatch({ type: "EMPTY_ENTRY" });
  }
};
```

## useContext
- useContext allows to persist a value at global level of the page. This eradicates the need for sending values down the hierarchy of objects or elements as parameters
- useContext achieves this by having two attributes, provider and consumer. The provider is defined as a wrapper around the root element, thus encapsulating the whole page and a value is set there globally
- wherever the value is needed, the consumer attribute provides the value. Example below:
```jsx
const ExampleContext = React.createContext();
...
return (
  <ExampleContext.Provider value={{ removeUser }}>
    <h2>Use Context Starts here !</h2>
    <ShowUserList users={users} />
  </ExampleContext.Provider>
);
...
const ShowMemberDetails = ({ user }) => {
  const { memId, memName } = user;
  const { removeUser } = useContext(ExampleContext);
  return (
    <div className="item">
      <p>{memName}</p>
      <button onClick={() => removeUser(memId)}>Remove</button>
    </div>
  );
};

```

## Custom Hooks 
- Allows reusability
- Using custom hooks, modules can be made to be exported for reuse
- Custom Hook must follow the naming convention of starting with word `use`. Example `useDate`, `useData`, `useProduct` etc.


## PropType 
- check on prop value existence and type before using


