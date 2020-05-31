# List iteams formating
import json
employ=[1,"lohi",23]
print("Id:{0[0]},name:{0[1]} , age:{0[2]}".format(employ))

emp={
    'Id':1 ,
    "Name":"lohidhasan",
    "age":23
}
emp1=json.dumps(emp)
result=json.loads(emp1)
print(result)
