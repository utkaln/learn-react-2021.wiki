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