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
