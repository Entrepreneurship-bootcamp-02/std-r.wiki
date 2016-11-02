https://www.meteor.com/tutorials/react/publish-and-subscribe
***
```shell
> meteor remove autopublish or remove insecure line 21 in .meteor/packages
```
***
imports/api/tasks.js 
```javascript
export const Tasks = new Mongo.Collection('tasks');

 

if (Meteor.isServer) {

  // This code only runs on the server

  Meteor.publish('tasks', function tasksPublication() {

    return Tasks.find();

  });

}

 

Meteor.methods({

  'tasks.insert'(text) {

    check(text, String);
```
***
imports/ui/App.jsx
```javascript
};
 
export default createContainer(() => {
  Meteor.subscribe('tasks'); // <=== 추가
 
  return {
    tasks: Tasks.find({}, { sort: { createdAt: -1 } }).fetch(),
    incompleteCount: Tasks.find({ checked: { $ne: true } }).count(),
```
***
