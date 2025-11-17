
# Blog Posts

##  1) TypeScript-এ Interface এবং Type এর পার্থক্য:
TypeScript-এ ``interface`` এবং ``type`` অনেক ক্ষেত্রে মিল থাকে, কিন্তু তাদের মধ্যে কিছু গুরুত্বপূর্ণ পার্থক্য আছে:

#### 1. Declaration Merging:
 - Interface: একাধিকবার একই নামের interface declare করলে TypeScript এগুলোকে merge করে।
  ```
interface User {
  name: string;
}

interface User {
  age: number;
}

// এখন User এর মধ্যে name এবং age দুইটাই আছে
  ```

- Type: একই নামের type declare করলে error দেয়, merge হয় না।


#### 2. Extending এবং Implementin:
- Interface: অন্য interface extend করা যায় এবং class implements করতে পারে।
- Type: type alias extend করতে পারলেও, class implement করতে পারবে না।

#### 3. Complex Types:
- Type: union, intersection, tuple ইত্যাদি complex type define করতে পারে।
```
type ID = string | number;

```
- Interface: union বা tuple define করা যায় না, শুধুমাত্র object shape define করা যায়।

#### 4. Use Case:
- Interface: সাধারণত object shapes বা class structures define করতে বেশি ব্যবহার হয়।
- Type: primitive, union, tuple, object ইত্যাদি define করতে বেশি flexible।

#### সারাংশ:
-  ``interface`` বেশি structured এবং mergeable।
- ``type`` বেশি flexible, কিন্তু mergeable নয়।




##  2) keyof Keyword এর ব্যবহার:
TypeScript-এ ``keyof`` keyword ব্যবহার করা হয় কোনো object বা type এর সমস্ত key এর ``union`` type তৈরি করার জন্য।

```
type User = {
  id: number;
  name: string;
  email: string;
};

// keyof ব্যবহার করে User type এর সব key এর union তৈরি করা
type UserKeys = keyof User;
// UserKeys এর মান হবে: "id" | "name" | "email"

// ব্যবহার উদাহরণ
function getProperty(user: User, key: UserKeys) {
  return user[key];
}

const user: User = { id: 1, name: "Abhijit", email: "abc@example.com" };
const userName = getProperty(user, "name"); // ঠিক আছে
// const userAge = getProperty(user, "age"); // Error: "age" User এর মধ্যে নেই

```


#### সারসংক্ষেপ:
``keyof`` ব্যবহার করে আমরা object এর properties কে type হিসেবে নিতে পারি এবং type-safe code লিখতে পারি।