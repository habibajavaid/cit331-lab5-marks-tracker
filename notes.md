 live-site..s
 
 https://habibajavaid.github.io/cit331-lab5-marks-tracker/


 Predictions (Task 1)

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

Objects and JSON (Task 2)

1. Why did only G3 change the original object?
Because G2 used the spread operator `{ ...record }` which makes a brand new copy, so changing the copy didn't affect the original. G3 just created a second reference (`same = record`) to the exact same object, so changing `same` also changed `record`.

2. Why is F2 undefined, and how would you fix it?
`read` is an arrow function, and arrow functions don't have their own `this`. To fix it, change it to a normal method: `read() { return this.label; }`.

3. When is ?? better than || ?
Use `??` when `0` or `""` (empty string) are valid values you want to keep. `||` treats `0` as false and replaces it, but `??` only falls back if the value is `null` or `undefined`. 

4. Which error name did JSON.parse produce for single-quoted text?
`SyntaxError` (because JSON strictly requires double quotes).

5. How do JSON.stringify and JSON.parse solve the localStorage issue?
localStorage can only save text, so `JSON.stringify` turns your objects into a text string to save, and `JSON.parse` turns that text back into real JavaScript objects when you load it.


[...records] makes a copy so that the .sort() method rearranges the copy instead of accidentally scrambling the original data array.




""
"Use a course code like CIT331 (3 or 4 letters, then 3 digits)."
"Total marks must be a whole number from 1 to 200."
{obtained: "Marks obtained cannot be more than the total."}



Step 5.5. Test the whole feature


Validation

The `^` and `$` anchors are important because they force the regex to match the entire string from start to finish; without the `^`, the pattern would match `123CIT331` because it just finds `CIT331` at the end of the string.

Step 6.5. Test the whole feature



Storage and security

1.Why did the hostile record not appear?  Because the `isValidRecord` function in `loadRecords()` checks the data types and rejects anything that doesn't match the expected format, so the malicious string was filtered out.
2.Which two defences protected you? Validating the data when loading it (in `storage.js`) and using `textContent` instead of `innerHTML` when drawing the table (in `app.js`).
3.Why is validating on the client alone not enough?** Because a user can easily bypass client-side validation using DevTools or by sending requests directly to the server, so the server must also validate all data.




Bug Log (Task 7)

1. Assignment instead of Comparison: Used `=` instead of `===` inside an `if` statement. This causes the condition to always be true because it assigns a value rather than comparing. Fix: Changed `if (x = 5)` to `if (x === 5)`.
2. String vs Number Addition: Added a string and a number together (e.g., `"10" + 5`), resulting in string concatenation (`"105"`) instead of mathematical addition. Fix: Converted the string to a number using `Number()` or `parseInt()` before adding.
3. Arrow Function `this`:Used an arrow function for an object method, causing `this` to be `undefined` because arrow functions do not have their own `this` context. Fix: Changed the arrow function to a regular short method: `read() { return this.label; }`.
4. Sorting without a Comparator:Used `.sort()` on an array of numbers without providing a comparison function, which sorts them as strings (alphabetically, e.g., `10` comes before `2`). Fix: Added a comparator function: `.sort((a, b) => a - b)`.
5. Off-by-One Error:A `for` loop used `<=` instead of `<` when looping through an array, causing it to go one step too far and return `undefined`. Fix: Changed `i <= arr.length` to `i < arr.length`.
6. Mutating the Original Array:Applied `.sort()` or `.reverse()` directly to the original data array, which changed the source data unexpectedly. Fix: Created a copy first using the spread operator: `[...arr].sort()`.
7. Falsy Zero (`||` vs `??`):Used the logical OR (`||`) operator to set a default value. If the real value is `0`, it incorrectly falls back to the default. Fix: Used the nullish coalescing operator (`??`), which only falls back if the value is `null` or `undefined`.
8. Missing `return`: A function performed a calculation but forgot the `return` keyword, causing the function to output `undefined` instead of the result. Fix:Added `return` before the calculation.
9. Unhandled JSON Parse: Used `JSON.parse()` on a string without a `try...catch` block. If the text is malformed, it throws a `SyntaxError` and crashes the entire script. Fix: Wrapped the `JSON.parse()` call in a `try...catch` block.
10. Using `innerHTML` for User Input: Inserted user-provided text into the page using `innerHTML`, which allows malicious HTML/scripts to execute (XSS). Fix: Used `textContent` instead, which treats the input as plain text and displays it safely.