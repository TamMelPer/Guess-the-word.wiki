Welcome to the Guess-the-word wiki!

***

How we started:

```
npx create-react-app jotto   
```
```
npm install --save-dev enzyme jest-enzyme enzyme-adapter-react-16      
```

***

First component:

Congrats.js

This component is going to be a functional component that is going to receive the success value from its parent via props, i.e. a value that indicates if the word has been successfully guessed. It shows the congrats message if success if true and will not show it if it is false. 
For the first test, I wrote a `setup` function that will use a shallow wrapper. We need props so `setup` will take props (true or false). Props, by default, will be an empty object. The [spread operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax) takes what is in the prop object and makes it a key-value pair. Also created a Test folder with a testUtils file and wrote a function `findByTestAttr` that we can import into all of our test files to avoid writing it repeatedly. 

We use props to pass information between components. We used [proptypes](https://github.com/facebook/prop-types) to test the data was being passed between components correctly, and installed [check-prop-types](https://www.npmjs.com/package/check-prop-types) to do this.

```
npm install --save prop-types 
```
```
npm install --save-dev check-prop-types   
```

![Summary of Abstractions](https://user-images.githubusercontent.com/71432715/110104515-26d99d80-7d9f-11eb-830c-5ec2ee58865e.png)