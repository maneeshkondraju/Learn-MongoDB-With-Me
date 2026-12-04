test> show dbs
admin     40.00 KiB
config   108.00 KiB
local     72.00 KiB
product  192.00 KiB
test> use product
switched to db product
# product> show tables
dept
emp
student
users
# product> db.users.find({fruits:{$elemMatch:{$in:["kiwi","pineapple"]}}},{username:1,fruits:1,_id:0})

# product> db.users.find({fruits:{$elemMatch:{$in:["Kiwi","Pineapple"]}}},{username:1,fruits:1,_id:0})
[
  { username: 'Rahul', fruits: [ 'Orange', 'Grapes', 'Pineapple' ] },
  {
    username: 'Priya',
    fruits: [ 'Apple', 'Strawberry', 'Kiwi', 'Banana' ]
  }
]
# product> db.users.find({},{username:1,fruits:1,_id:0}).forEach(ele=>ele.fruits.length>2?console.log(ele):"");
{ username: 'Manish', fruits: [ 'Apple', 'Banana', 'Mango' ] }
{ username: 'Rahul', fruits: [ 'Orange', 'Grapes', 'Pineapple' ] }
{
  username: 'Priya',
  fruits: [ 'Apple', 'Strawberry', 'Kiwi', 'Banana' ]
}
{ username: 'Sneha', fruits: [ 'Mango', 'Banana', 'Papaya', 'Apple' ] }
{ username: 'Arjun', fruits: [ 'Watermelon', 'Orange', 'Apple' ] }

# product> db.users.find({fruits:{$all:["Banana","Apple"]}},{username:1,fruits:1,_id:0})
[
  { username: 'Manish', fruits: [ 'Apple', 'Banana', 'Mango' ] },
  {
    username: 'Priya',
    fruits: [ 'Apple', 'Strawberry', 'Kiwi', 'Banana' ]
  },
  { username: 'Sneha', fruits: [ 'Mango', 'Banana', 'Papaya', 'Apple' ] }
]
# product> db.users.find({
|     fruits: {
|         $size: 3
|     }
| });
[
  {
    _id: 1,
    username: 'Manish',
    gender: 'Male',
    dob: ISODate('2004-05-15T00:00:00.000Z'),
    fruits: [ 'Apple', 'Banana', 'Mango' ]
  },
  {
    _id: 2,
    username: 'Rahul',
    gender: 'Male',
    dob: ISODate('2003-08-20T00:00:00.000Z'),
    fruits: [ 'Orange', 'Grapes', 'Pineapple' ]
  },
  {
    _id: 5,
    username: 'Arjun',
    gender: 'Male',
    dob: ISODate('2002-07-12T00:00:00.000Z'),
    fruits: [ 'Watermelon', 'Orange', 'Apple' ]
  }
]

# cursor methods
sort
skip
limit
pretty
to array
to json
map
count
