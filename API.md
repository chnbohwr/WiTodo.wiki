## 1. Create

* URL: https://ney73tbpg9.execute-api.us-east-1.amazonaws.com/dev/todoList/create

* Params:
```
{
  "userId":1,
  "todo":"制訂API"
}
```
* Response:
```
{
  "statusCode":200,
  "message":"Success"/"Fail",
  "body":"[]"  
}
```

## 2. Update

* URL: https://ney73tbpg9.execute-api.us-east-1.amazonaws.com/dev/todoList/update

* Params:
```
{
  "userId":1,
  "todoId":1,
  "todo":"三天內完成API"
}
```
* Response:
```
{
  "statusCode":200,
  "message":"Success"/"Fail",
  "body":"[]"
}
```

## 3. Delete

* URL: https://ney73tbpg9.execute-api.us-east-1.amazonaws.com/dev/todoList/delete

* Params:
```
{
  "userId":1,
  "todoId":1
}
```
* Response:
```
{
  "statusCode":200,
  "message":"Success"/"Fail",
  "body":"[]"
}
```

## 4. List

* URL: https://ney73tbpg9.execute-api.us-east-1.amazonaws.com/dev/todoList/list

* Params:
```
{
  "userId":1
}
```
* Response:
```
{
  "statusCode":200,
  "message":"Success"/"Fail",
  "body":"[{"todoId":0,"todo":"制定API"},
           {"todoId":1,"todo":"serverless 初始架構"}]"
}
```