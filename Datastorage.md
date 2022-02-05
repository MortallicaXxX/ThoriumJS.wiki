Thorium.Datastorage API

Insert
```js

//Sync
Datasctorage.Collection("user").Insert({name:"martin"},function(error,result){
 if(error)throw error;
 else console.log(result);
})

//Async
const result = await Datastorage.Collection("user").Insert({name:"martin"});

```

Find
```js

//Sync
Datasctorage.Collection("user").find({name:"martin"},function(error,result){
 if(error)throw error;
 else console.log(result);
})

//Async
const result = await Datastorage.Collection("user").find({name:"martin"});

```