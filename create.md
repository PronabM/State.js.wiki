# Create

## Objective
Appends property in the existing state (mutates the original state). The is called using two parameters. The first parameter is where to append the state and the second being what property to append.

## Implementation
If two parameters are passed the the first parameter is split with "." (dot) and traversed in a sequence, and the property is added to the required position with the given value.

```javascript
myState.create('range.type',    {
    absolute: true
});
```
If we do ```myState.getState()``` the following output is shown
```javascript
{
    range: {
        start: 1, 
        end: 5, 
        type: {
            absolute: true 
        }
    },
    visible: true 
}
```