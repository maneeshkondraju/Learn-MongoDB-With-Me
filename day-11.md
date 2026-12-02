
test> use product
switched to db product
product> db.emp.find({ename:{$regex:"^s"}})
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
  },
  {
    _id: ObjectId('6b03b4e35a980ee49fe24d98'),
    empno: 7788,
    ename: 'scott',
    job: 'analyst',
    mgr: 7566,
    hiredate: ISODate('1987-04-19T00:00:00.000Z'),
    sal: 3000,
    comm: null,
    deptno: 20
  }
]
product> // waqtd who are getting comm more than sal

product> db.emp.find({$expr:{$gt:['$comm','$sal']}},{ename:1,sal:1,comm:1,_id:0})
[ { ename: 'martin', sal: 1250, comm: 1400 } ]
product> db.emp.find({$expr:{$gt:[{$multiply:['$sal',12]},12000]}},{ename:1,_id:0,annual_sal:{$multiply:['$sal',12]}})
[
  { ename: 'allen', annual_sal: 19200 },
  { ename: 'ward', annual_sal: 15000 },
  { ename: 'jones', annual_sal: 35700 },
  { ename: 'martin', annual_sal: 15000 },
  { ename: 'blake', annual_sal: 34200 },
  { ename: 'clark', annual_sal: 29400 },
  { ename: 'scott', annual_sal: 36000 },
  { ename: 'king', annual_sal: 60000 },
  { ename: 'turner', annual_sal: 18000 },
  { ename: 'adams', annual_sal: 13200 },
  { ename: 'ford', annual_sal: 36000 },
  { ename: 'miller', annual_sal: 15600 }
]
product> db.emp.find({$expr:{$gt:[{$multiply:['$sal',12]},30000]}},{ename:1,_id:0,annual_sal:{$multiply:['$sal',12]}})
[
  { ename: 'jones', annual_sal: 35700 },
  { ename: 'blake', annual_sal: 34200 },
  { ename: 'scott', annual_sal: 36000 },
  { ename: 'king', annual_sal: 60000 },
  { ename: 'ford', annual_sal: 36000 }
]
product> db.emp.find({$expr:{$gt:[{$multiply:['$sal',6]},12000]}},{ename:1,_id:0,annual_sal:{$multiply:['$sal',12]}})
[
  { ename: 'jones', annual_sal: 35700 },
  { ename: 'blake', annual_sal: 34200 },
  { ename: 'clark', annual_sal: 29400 },
  { ename: 'scott', annual_sal: 36000 },
  { ename: 'king', annual_sal: 60000 },
  { ename: 'ford', annual_sal: 36000 }
]
product> db.emp.find({$expr:{$gt:[{$multiply:['$sal',6]},12000]}},{ename:1,_id:0,annual_sal:{$multiply:['$sal',6]}})
[
  { ename: 'jones', annual_sal: 17850 },
  { ename: 'blake', annual_sal: 17100 },
  { ename: 'clark', annual_sal: 14700 },
  { ename: 'scott', annual_sal: 18000 },
  { ename: 'king', annual_sal: 30000 },
  { ename: 'ford', annual_sal: 18000 }
]
product> db.emp.find({$expr:{$gt:[{$multiply:['$sal',3]},12000]}},{ename:1,_id:0,annual_sal:{$multiply:['$sal',3]}})
[ { ename: 'king', annual_sal: 15000 } ]
product> db.emp.find({empno:{$mod:[2,1]}},{ename:1,empno:1,sal:1,_id:0})
[
  { empno: 7369, ename: 'smith', sal: 800 },
  { empno: 7499, ename: 'allen', sal: 1600 },
  { empno: 7521, ename: 'ward', sal: 1250 },
  { empno: 7839, ename: 'king', sal: 5000 }
]

product> db.emp.find({$where:function(){return this.sal > 2000}},{ename:1,sal:1,_id:0})
[
  { ename: 'jones', sal: 2975 },
  { ename: 'blake', sal: 2850 },
  { ename: 'clark', sal: 2450 },
  { ename: 'scott', sal: 3000 },
  { ename: 'king', sal: 5000 },
  { ename: 'ford', sal: 3000 }
]
product> // display the document whose name is king

product> db.emp.find({$where:function(){return this.ename = "king"}},{ename:1,sal:1,_id:0})
[
  { ename: 'smith', sal: 800 },
  { ename: 'allen', sal: 1600 },
  { ename: 'ward', sal: 1250 },
  { ename: 'jones', sal: 2975 },
  { ename: 'martin', sal: 1250 },
  { ename: 'blake', sal: 2850 },
  { ename: 'clark', sal: 2450 },
  { ename: 'scott', sal: 3000 },
  { ename: 'king', sal: 5000 },
  { ename: 'turner', sal: 1500 },
  { ename: 'adams', sal: 1100 },
  { ename: 'james', sal: 950 },
  { ename: 'ford', sal: 3000 },
  { ename: 'miller', sal: 1300 }
]
product> db.emp.find({$where:function(){return this.ename == "king"}},{ename:1,sal:1,_id:0})
[ { ename: 'king', sal: 5000 } ]
product> db.emp.find({$where:function(){return this.sal >= 3000}},{ename:1,sal:1,_id:0})
[
  { ename: 'scott', sal: 3000 },
  { ename: 'king', sal: 5000 },
  { ename: 'ford', sal: 3000 }
]