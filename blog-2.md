# TypeScript এ Generics


## Introduction :
TypeScript এ code লিখতে গেলে অনেক সময় এমন function বা component বানাতে হয় যেটা different type এর data নিয়ে কাজ করতে পারে। কিন্তু any use করলে type safety চলে যায়। এই সমস্যার সমাধান হলো Generics। Generics আমাদের reusable এবং strictly typed component বা function বানাতে দেয়।

## Body Paragraphs :

Generics মানে হচ্ছে এমন একটা জিনিস যেটা type কে variable এর মতো treat করে। মানে function বা component বানানোর সময় exact type fix না করে , পরে যখন call করা হবে তখন type decide হবে।
generic কে আমরা বিভিন্ন জিনিস এর সাথে use করতে পারি array, object, interface , generic constraint

 ### Generic with Array :

type GenericArray<T> = Array<T>;

const friends : GenericArray<string>  = ["sanjid", "zaman","khan"];
const rollNumbers:  GenericArray<number>  = [4,7,16];

const isEligibleList: GenericArray<boolean> =[true,false,true];

এই খানে GenericArray<T> একটা generic type। যখন GenericArray<string> লেখা হয় তখন array এ শুধু string নেওয়া যাবে। যখন GenericArray<number> লেখা হয় তখন শুধু number নেওয়া যাবে। একই type দিয়ে different ধরনের array বানানো যাচ্ছে।

### Generic with Object :

type User = {name:string; age:number}

const userList : GenericArray<User> =[
     {
        name : "sanjid",
        age  : 23
     },
     {
        name: "khan",
        age : 55
     }
]

এই খানে GenericArray<User> use করে object এর array বানানো হয়েছে। প্রতিটা object কে User type follow করতেই হবে। কোনো object এ name বা age না থাকলে TypeScript error দিবে।

### Generic Function :

const createArrayWithGeneric= <T>(value: T): T[] =>{
    return [value];
}

const arrString = createArrayWithGeneric("Apple");
const arrNum = createArrayWithGeneric(216);
const arrBool = createArrayWithGeneric(true);
const arrObj = createArrayWithGeneric({
    id:123,
    name: "Sanjid",
})

এই খানে createArrayWithGeneric function টা যেকোনো type এর value নিতে পারে। string দিলে T হয় string , number দিলে T হয় number। TypeScript নিজেই বুঝে নেয় type টা কী। ফলে আলাদা আলাদা function না বানিয়ে একটা function দিয়েই কাজ হয়ে যাচ্ছে।

### Generic with Interface :

interface UserData<T> {
    name: string;
    age: number;
    dept: T;
}

const user1: UserData<string> = {
    name: "Sanjid",
    age: 23,
    dept: "CSE",
}

const user2: UserData<number> = {
    name: "Khan",
    age: 25,
    dept: 101,
}

এই খানে UserData<T> একটা generic interface। dept এর type fix না করে generic রাখা হয়েছে। যখন UserData<string> লেখা হয় তখন dept এ string আসবে। যখন UserData<number> লেখা হয় তখন dept এ number আসবে। একই interface দিয়ে different ধরনের data handle করা যাচ্ছে।


### Generic Constraint :

type Student = {id:number, name:string}

const addStudentToCourse =<T extends Student> (studentInfo:T) =>{
     return{
        course:"Next Level",
        ...studentInfo
     }
}

const student1 ={
    id:123,
    name:"Sanjid",
    hasPen:true,
}

এই খানে T extends Student মানে হলো T যাই হোক না কেন তার মধ্যে id আর name থাকতেই হবে। student1 এ extra property hasPen আছে তারপরও কাজ করবে কারণ required field গুলো আছে। এই ভাবে constraint দিয়ে Generic কে আরো safe করা যায়।



# Conclusion
Generics use করলে একই function বা type দিয়ে different ধরনের data safely handle করা যায়। any এর মতো type safety নষ্ট না করে বরং TypeScript কে আরো smart রাখা যায়।