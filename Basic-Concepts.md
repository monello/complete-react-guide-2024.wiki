## The `Rest`-operator
`{var1, var2, ...restOfProps}`
* [Used during component props destructuring](https://github.com/monello/complete-react-guide-2024/commit/7bc74f4619b55bc521a8fe2a718b4fce05f16364)

## The `Spread`-operator
`<SomeComponent {...someObject}>`

`const copyOfObj = {...Obj}`

`const copyOfArr = [...Arr]`

* [Spread props into a custom component](https://github.com/monello/complete-react-guide-2024/commit/d844852f4742ff66266c13a7346c70b442a24bac)
* [Used to assign all the keys and values as props to a component](https://github.com/monello/complete-react-guide-2024/commit/7bc74f4619b55bc521a8fe2a718b4fce05f16364)
* [Using the spread-operator to deep-copy multi-dimensional array](https://github.com/monello/complete-react-guide-2024/commit/f45ed26345617100545c017e0f8f1f08a57119d9)

Cool destructuring trick, to get a copy of an object excluding ceratin props:
```typescript
const someObject = {
  propOne: 'value one',
  foo: 'foo value',
  propThree: 'xyz'
};

const {foo, ...newObjectExludingFoo} = someObject;
```

`foo` is now just 'foo value'
and `newObjectExcludingFoo` is now this:
```typescript
{
  propOne: 'value one',
  propThree: 'xyz'
}
```


## Deep copy complex values: References, Objects - non-primitives
* [Deep copy multi-dimensional arrays](https://github.com/monello/complete-react-guide-2024/commit/f45ed26345617100545c017e0f8f1f08a57119d9)
* [Another example of deep copying and multidimentional array](https://github.com/monello/complete-react-guide-2024/commit/a8ca2359f238d5958ca02c7cffe5e70aa6519d57)
