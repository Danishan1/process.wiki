## JavaScript Learn-by-Doing: With Questions & Answers

---

### **1. Datatypes & Variables**

#### 1. Declare a variable `name` and assign your full name to it. Print it.

```js
let name = "John Doe";
console.log(name);
```

#### 2. Create variables for age, isStudent (boolean), and favorite color. Log them together.

```js
let age = 22;
let isStudent = true;
let favoriteColor = "Blue";
console.log(age, isStudent, favoriteColor);
```

#### 3. What happens if you declare a variable without assigning a value?

```js
let city;
console.log(city); // undefined
```

#### 4. Reassign a `let` variable and try the same with a `const` — what error do you get?

```js
let language = "JavaScript";
language = "Python"; // Works fine

const pi = 3.14;
pi = 3.1415; // TypeError: Assignment to constant variable
```

#### 5. Use `typeof` to check the data type of different values.

```js
console.log(typeof 10);         // number
console.log(typeof "hello");   // string
console.log(typeof true);      // boolean
console.log(typeof undefined); // undefined
console.log(typeof null);      // object (weird quirk in JS)
```

#### 6. Add string "10" and number 10.

```js
let a = "10";
let b = 10;
console.log(a + b); // "1010" (string concatenation)
```

#### 7. Convert a string to a number and vice versa.

```js
let str = "123";
let num = Number(str);
console.log(num); // 123

let num2 = 456;
let str2 = String(num2);
console.log(str2); // "456"
```

#### 8. Use template literals.

```js
let name = "Alex";
let age = 25;
console.log(`Hello, I’m ${name} and I’m ${age} years old.`);
```

---

### **2. Operators**

#### 1. Perform +, -, \*, /, % on two numbers.

```js
let x = 10, y = 3;
console.log(x + y); // 13
console.log(x - y); // 7
console.log(x * y); // 30
console.log(x / y); // 3.333...
console.log(x % y); // 1
```

#### 2. Try prefix and postfix ++ and --.

```js
let a = 5;
console.log(++a); // 6 (prefix increments first)
console.log(a++); // 6 (postfix returns then increments)
console.log(a);   // 7
```

#### 3. Use +=, -=, \*=, /= operators.

```js
let n = 20;
n += 5;  // 25
n -= 3;  // 22
n *= 2;  // 44
n /= 4;  // 11
console.log(n);
```

#### 4. Compare with == and ===.

```js
let a = "5";
let b = 5;
console.log(a == b);  // true (type coercion)
console.log(a === b); // false (strict equality)
```

#### 5. Check if number is between 10 and 20.

```js
let num = 15;
console.log(num > 10 && num < 20); // true
```

#### 6. Check user is "admin" or "editor".

```js
let role = "admin";
console.log(role === "admin" || role === "editor"); // true
```

#### 7. Flip a boolean.

```js
let isOnline = false;
console.log(!isOnline); // true
```

---

### **3. Control Flow**

#### 1. Check even or odd.

```js
let num = 8;
if (num % 2 === 0) {
  console.log("Even");
} else {
  console.log("Odd");
}
```

#### 2. Age check for access.

```js
let age = 17;
if (age >= 18) {
  console.log("Access Granted");
} else {
  console.log("Access Denied");
}
```

#### 3. Number sign check.

```js
let number = 0;
if (number > 0) {
  console.log("Positive");
} else if (number < 0) {
  console.log("Negative");
} else {
  console.log("Zero");
}
```

#### 4. Grading system.

```js
let score = 85;
if (score >= 90) {
  console.log("A");
} else if (score >= 80) {
  console.log("B");
} else if (score >= 70) {
  console.log("C");
} else {
  console.log("F");
}
```

#### 5. Login simulation.

```js
let username = "admin";
let password = "1234";

if (username === "admin" && password === "1234") {
  console.log("Welcome");
} else {
  console.log("Try again");
}
```

#### 6. Switch day of week.

```js
let day = 3;
switch(day) {
  case 1: console.log("Monday"); break;
  case 2: console.log("Tuesday"); break;
  case 3: console.log("Wednesday"); break;
  case 4: console.log("Thursday"); break;
  case 5: console.log("Friday"); break;
  case 6: console.log("Saturday"); break;
  case 7: console.log("Sunday"); break;
  default: console.log("Invalid Day");
}
```

#### 7. Fruit price switch.

```js
let fruit = "mango";
switch (fruit) {
  case "apple": console.log("₹10"); break;
  case "mango": console.log("₹15"); break;
  default: console.log("Not Available");
}
```

### **Basic Level**

#### 1. **Print numbers from 1 to 10 using a `for` loop**

```js
for (let i = 1; i <= 10; i++) {
  console.log(i);
}
```

#### 2. **Print all even numbers from 1 to 20**

```js
for (let i = 1; i <= 20; i++) {
  if (i % 2 === 0) console.log(i);
}
```

#### 3. **Print all odd numbers from 1 to 15 using a `while` loop**

```js
let i = 1;
while (i <= 15) {
  if (i % 2 !== 0) console.log(i);
  i++;
}
```

#### 4. **Use a `do...while` loop to print "Hello World" 5 times**

```js
let count = 0;
do {
  console.log("Hello World");
  count++;
} while (count < 5);
```

#### 5. **Calculate the sum of numbers from 1 to 100 using a loop**

```js
let sum = 0;
for (let i = 1; i <= 100; i++) {
  sum += i;
}
console.log("Sum:", sum);
```

---

### **Array-Based Loop Questions**

#### 6. **Loop through an array of names and print each one**

```js
const names = ["Alice", "Bob", "Charlie"];
for (let name of names) {
  console.log(name);
}
```

#### 7. **Print only the names starting with the letter "A"**

```js
const names = ["Alice", "Bob", "Amanda", "Zack"];
for (let name of names) {
  if (name.startsWith("A")) console.log(name);
}
```

#### 8. **Count how many numbers in an array are greater than 50**

```js
const numbers = [10, 60, 80, 30, 55];
let count = 0;
for (let num of numbers) {
  if (num > 50) count++;
}
console.log("Count:", count);
```

#### 9. **Multiply each number in an array by 2**

```js
const nums = [2, 4, 6];
for (let num of nums) {
  console.log(num * 2);
}
```

#### 10. **Loop through an array in reverse and print elements**

```js
const items = ["a", "b", "c", "d"];
for (let i = items.length - 1; i >= 0; i--) {
  console.log(items[i]);
}
```

---

### **Intermediate Challenges**

#### 11. **Reverse a string using a loop**

```js
let str = "hello";
let reversed = "";
for (let i = str.length - 1; i >= 0; i--) {
  reversed += str[i];
}
console.log("Reversed:", reversed);
```

#### 12. **Find the largest number in an array**

```js
const numbers = [5, 99, 23, 88, 45];
let max = numbers[0];
for (let num of numbers) {
  if (num > max) max = num;
}
console.log("Max:", max);
```

#### 13. **Find factorial of a number using a `for` loop**

```js
let n = 5;
let factorial = 1;
for (let i = 1; i <= n; i++) {
  factorial *= i;
}
console.log("Factorial:", factorial);
```

#### 14. **Multiplication table of 5**

```js
for (let i = 1; i <= 10; i++) {
  console.log(`5 x ${i} = ${5 * i}`);
}
```

#### 15. **FizzBuzz from 1 to 50**

```js
for (let i = 1; i <= 50; i++) {
  if (i % 3 === 0 && i % 5 === 0) console.log("FizzBuzz");
  else if (i % 3 === 0) console.log("Fizz");
  else if (i % 5 === 0) console.log("Buzz");
  else console.log(i);
}
```

