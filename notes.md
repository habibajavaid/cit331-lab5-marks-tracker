## Predictions (Task 1)

| Line | My prediction | Actual |
|---|---|---|
| C1 | 101 | 101 |
| C2 | 102 | 102 |
| C3 | 0 | 1 |
| C4 | false | true |
| C5 | false | false |
| Order of D1 to D5 | D1, D2, D3, D5, D4 | D1, D2, D3, D5, D4 |


Uncaught ReferenceError: Cannot access 'isPass' before initialization
    at playground.js:7:13


    (read) should be written as a short method instead of an arrow function because arrow functions do not have their own (this) binding; using a regular method ensures (this) correctly refers to the (broken) object so (this.label) returns "arrow".