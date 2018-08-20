This summer I completed an internship (LINK isaac's post) at Scott Logic, in their Newcastle office. Having little experience of real software projects, I found I have learnt a lot from this experience. We worked on a kiosk for the honesty store that would allow users to send themselves slack reminder to pay for the item.

For this we used react/redux for UI, Tensorflow to create (link to will's post?) a machine learning model to identify the products and cloud-based services provided by Google’s Firebase for hosting, cloud functions and storage. In this blog I will discuss code practices for use with react and redux.

[React](https://reactjs.org/) as you probably know, is a javascript library. It is efficient, Simplifies complex UIs with the help of smaller code blocks called components and can walk your dog (one of those is a lie). [Redux](https://redux.js.org/basics/usagewithreact) can be used with react to share state information amongst components without having it pass it through others.

## Top Tips

### Functional components
Here we have 2 components, the first extends the React component, whereas the second is a functional component,
```JSX 
class ShoppingList extends Component {
  render() {
    return (
      <div className="shopping-list">
        <ul>
          {this.props.items.map(item => (<li>item</li>))}
        </ul>
      </div>
    );
  }
}

// Example usage: <ShoppingList items={["Wand", "Robes", "Owl", 
//                                               "Bertie Bott's Every Flavour Beans"]} /> 
```
```JSX 
const ShoppingList = props => {
    return (
      <div className="shopping-list">
        <ul>
          {this.props.items.map(item => (<li>item</li>))}
        </ul>
      </div>
    )
}
``` 
What is the difference between the functionalities of the 2 components?
None, they do the same thing. So we can use either one right?  A functional component (2nd example) can't have a state or lifecycle methods, this makes the code simpler. Simpler code should be strived for when possible.
  
### Avoiding redundant information in Redux
As an example, we might store information about a user in the store. Like so, 
```JSON 
{
"age": 15,
"isAdult": false
}
```
The 2nd property is completely redundant. It might mean you don't have to do a `state.age > 17` check after fetching the age, but it also means you need to do that check every time you set the age, and in larger applications will just make the store cluttered. In addition, this would cause issues if you wanted to test for teenagers and/or babies.  Another example of redundant information is
```JSON
{
  "pets": {
    "Hedwig": {"type": "owl", "gender": "female"},
    "Scabbers": {"type": "Rat", "gender": "male"},
    "Trevor": {"type": "Toad", "gender": "male"},
    "Crookshanks": {"type": "Cat", "gender": "male"}
  },
    "selectedPet": {"name": "Hedwig", "type": "owl", "gender": "female"}
}
```
Here we can set `state.selectedPet` to `"Hedwig"` and then any component that needs the rest of the information can get it from `state.pets`.

### Selectors
Using the above technique can easily lead you to make another mistake, passing too much information from the state to a component. Take the above example, and say the component only needs to know the details of the selected pet. You could pass its name and all the pets as separate props and have the component go through the list of pets to get the selected pet. This component is given too much information, is doing unnecessary work and because of this is less reusable. We want it to be dumb because the less your component can do, the less it can do wrong. So instead we should use this,

```javascript
const getSelectedPet = state => 
  {...state.pets[state.selectedPet], name: state.selectedPet}

const mapStateToProps = state => {
  return {
    pet: getSelectedPet(state);
  };
}; 
```
where we have made use of the [spread notation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax). This means that the prop never sees information it doesn't need.

### Passing functions as props
As you might already know `onClick={this.addStudent}` is more efficient than `onClick={() => this.addStudent()}`, because the latter creates a new function. There might be cases such as when you need to pass in an argument where the former is not suitable. However, the thing to remember is that in React, components are rerendered when they are updated, which means that the function would be created multiple times and it can create unnecessary performance issues.

### ComponentWillUnmount
ComponentWillUnmount is a lifecycle method that is called just before a component unmounts (is no longer rendered). This should be used to clean up, such as clearing timeouts and intervals.

### Bonus tip - Get dev tools
The dev tools for React and Redux are very useful. React giving you information on what components have been rendered, their state and props. Redux lets you see the action history, with the full state and the action at each stage. You can also change the state of components and Redux store.

## Conclusion
To conclude React and Redux, are very useful but not magical. Remember to keep things simple and clear up after yourself.