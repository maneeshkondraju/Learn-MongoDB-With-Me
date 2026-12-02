__day-10__

test> use product
switched to db product
product> show tables
dept
emp

product> db.student.insertMany([{_id:1,sname:'ram'},{_id:2,sname:'sam',skills:'fullstack',age:21}]);
{ acknowledged: true, insertedIds: { '0': 1, '1': 2 } }
product> db.student.find({skills:{$exists:true}})
[ { _id: 2, sname: 'sam', skills: 'fullstack', age: 21 } ]
product> db.student.insertOne({_id:3,sname:'tom',age:22,skills:null})
{ acknowledged: true, insertedId: 3 }
product> db.student.find()
[
  { _id: 1, sname: 'ram' },
  { _id: 2, sname: 'sam', skills: 'fullstack', age: 21 },
  { _id: 3, sname: 'tom', age: 22, skills: null }
]
product> db.student.find({skills:{$exists:true}})
[
  { _id: 2, sname: 'sam', skills: 'fullstack', age: 21 },
  { _id: 3, sname: 'tom', age: 22, skills: null }
]
product> db.student.find({skills:{$exists:false}})
[ { _id: 1, sname: 'ram' } ]
product> db.student.find({_id:{$exists:false}})

product> db.student.find({sname:{$exists:false}})

product> db.student.find({sname:{$exists:true}})
[
  { _id: 1, sname: 'ram' },
  { _id: 2, sname: 'sam', skills: 'fullstack', age: 21 },
  { _id: 3, sname: 'tom', age: 22, skills: null }
]
product> db.emp.find({ename: { $type: "string" }})
[
  {
    _id: ObjectId('6b03b4e35a980ee49fe24d91'),
    empno: 7369,
    ename: 'smith',
    job: 'clerk',
    mgr: 7902,
    hiredate: ISODate('1980-12-17T00:00:00.000Z'),
    sal: 800,
    comm: null,
    deptno: 20
  }
]