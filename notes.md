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