First App

Premièrement on vas mettre en place la vue de notre application.
Celle-ci contiendra tout ses composants.

```js

class MyVue extends thorium.View{

 static Section = class extends thorium.Component.Section{
  constructor(){
   super({
    prop : { text : "MaSection" }
   });
  }
 } 

 constructor(){
  super({
   childrens : [
    new MyVue.Section()
   ]
  });
 }

}

```

On vas ensuite le link dans notre fichier HTML, et on vas instancier notre vue avec `thorium.View(component).Show();`

```html

<html>
 <head>
  <script src="thorium.js" type="text/javascript"></script>
 </head>
 <body>
 </body>
 <script type="text/javascript">
  thorium.View(MyVue).Show();
 </script>
</html>

```