# Title: TypeScript এ any vs unknown এবং Type Narrowing



## Introduction :
JavaScript এ code run করলে অনেক সময় run-time এ error ধরা পড়ে। এই error থেকে বাঁচতে TypeScript এ use করা হয়। TypeScript আমাদের code এ type safety দেই , যাতে code এ ভুল কম হয় এবং runtime error কমানো যাই..

## Body Paragraphs :
JavaScript এ Primitive datatypes হচ্ছে String, Number, Boolean, Undefined, Null , BigInt , .. কিন্তু TypeScript এ এইসব এর পাশাপাশি ২ টা extra জিনিস থাকে সেটা বলো any, unknown.

### Why is any labeled a "type safety hole?

tslet name : any = "Sanjid";

name.toUpperCase();
name.push(10);
এই খানে Uppercase এ কোনো problem হবে না। কিন্তু push এর ক্ষেত্রে runtime এ crash করবে.. any typeScript এর type check safety off করে দেই। ফলে তা javascript এর মতো behave করে.. এই ক্ষেত্রে any code এর safety break করে।

why is unknown the safer choice for handling unpredictable data?
tslet data : unknown = "Hello";

data.toUpperCase();
এই ক্ষেত্রে typeScript error দিবে। কারণ এই খানে typeScript আগে type check এ focus করে use করার আগে। unknown এর ক্ষেত্রে আগে type check করতে হবে must। ফলে code safe থাকে & code এর safety break হয় না।

### What is Type Narrowing?

Type Narrowing মানে হচ্ছে একটা broad type কে check করে আরো specific type এ convert করা।

type Input = string | number;

function showValue(value: Input) {
    if (typeof value === "string") {
        console.log("String value:", value.toUpperCase());
    } else {
        console.log("Number value:", value.toFixed(2));
    }
}

এই খানে typeof value === "string" এ typeScript বুঝে value string ফলে string কে UpperCase() এ convert করে। যদি type string না হয় তাহলে else এর part টুকু execute হয়... তখন typeScript বুঝে value এখন number.




function showDate(value: Input) {
    if (value instanceof Date) {
        console.log("Year:", value.getFullYear());
    } else {
        console.log("String value:", value.toUpperCase());
    }
}


এই খানে প্রথম ক্ষেত্রে value এখন Date object এই জন্য আমরা value.getFullYear() করতে পারলাম.. যদি value Date object না হয় তখন হবে value string। এই ক্ষেত্রে আমরা value কে Uppercase এ convert করতে পারবো। instanceof মানে এটা কি কোনো নির্দিষ্ট class/object এর part কি check করা।

typeof-----> primitive check(string, number)
instanceof----> object check(Array,Date,Class)


# Conclusion:
আমরা real life project এ any void করবো কারণ এটা type safety rules break করে typeScript এর.. আর unknown use করা better কারণ এটা type check করতে বাধ্য করে.. Type Narrowing ব্যবহার করে data safe ভাবে handle করা যাই..

