[REACT](https://reactjs.org/) as you probably know, is a javascript library. It is efficient, allows complex UIs to be created from small isolated code blocks called components and can walk your dog (one of those is a lie).
**- talk about redux**

**## uses**
**?? - Not sure on target audience, do I need this? (mention differnt grouping)**
**## not so good **
**??**
**## How to REACT-**

### functional components
Here we have a 2 different ShoppingList components, 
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

// Example usage: <ShoppingList items={["Wand", "Robes", "Owl", "Bertie Bott's Every Flavour Beans"]} /> 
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
None, they do the same thing. So we can use either one right? Well that would be like saying that using `let` is the same as using `const` in cases where we don't reassign. A functional component (2nd example) can't have a state or lifecycle methods, this makes the code simpler which is what we want. 
  
### redux store


### selectors

### containers

### lifecycle method uses

### use of arrow functions

###BONUS - get dev tools