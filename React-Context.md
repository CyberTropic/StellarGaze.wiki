## How to Avoid Prop Drilling
### Use Contexts!

```jsx 
const UserContext = React.createContext()
```
this returns both a provider and a consumer, properties of UserContext\
to set up provider:
```jsx
render(){
return(
<UserContext.Provider value = {this.state.user}>
<Main />
</UserContext.Provider>
```
Now suppose a NavBar() function/component is in main
```jsx
function NavBar(){
return(
 <UserContext.Consumer>
 ##HTML GOES HERE##
  </UserContext.Consumer>
)
}
```
You'll get a "render not a function" ,so that's why you use arrow function!

```jsx
function NavBar(){
return(
	<UserContext.Consumer>
	{value => <nav>
	<span> Hello, {value}!</span>
		</nav>
	}
  </UserContext.Consumer>
);
}
```
But, this is kinda #gross no?\
solution: useContext hooks!\
what is a hook? - let you use state without writing a class

```jsx
import React, {useContext} from 'react':
```

Then, you can keep your provider wrapper, but you don't need the consumer wrapper
```jsx
function Navbar() {
  const { firstName, lastName } = useContext(UserContext);

  return (
    <nav>
      <span className="title">Cool App</span>

      <span>
        Hello, {firstName} {lastName}!
      </span>
    </nav>
  );
}
```

full code:\
https://codesandbox.io/s/5zv4xm1pyk
