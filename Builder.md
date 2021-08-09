Thorium utilise un builder baser sur la lib DOM pour générer les éléments de l'interface.
Respectivement l'interface se compose d'un GUI (general user interface) , contenant des UI (user interface) , contenant des UIelement (user interface element) qui peuvent aussi contenir des UI , etc...
Ce système permet de simuler les nœuds des élémements HTML.

Comment utiliser le builder ?
Comment mettre en place la structure d'un élément d'interface ainsi que de l'intégrer dans la globalité.
<code>
new UI([<br>
type:"div",<br>
  prop:{id:"div-test"},<br>
  proto : {<br>
    onInitialise : function(){<br>
      console.log(this);<br>
    }<br>
  }<br>
]).buildIn(document.body).then(function(result){<br>
 result.children[0].initialise();<br>
})<br>

Génèrera une div dans le body. Après sa génèration on fais passer un signal d'initialisation dans la chaine des élément générer.

class boutton extends thorium.components{<br>
  constructor(text){<br>
    super({<br>
      type:"boutton",<br>
      childrens:[<br>
        {<br>
           type:"p",<br>
           prop:{text:text}<br>
        }<br>
      ],<br>
      proto : {<br>
        onInitialise : function(){<br>
          console.log("onInitialise",this);<br>
        },<br>
        onMouseDown: function(){<br>
          console.log("onMouseDown",this);<br>
        },<br>
        onMouseUp: function(){<br>
          console.log("onMouseUp",this);<br>
        },<br>
        onMouseEnter: function(){<br>
          console.log("onMouseEnter",this);<br>
        },<br>
        onMouseLeave: function(){<br>
          console.log("onMouseLeave",this);<br>
        }<br>
      }<br>
    })<br>
  }<br>
}<br>

thorium.GUI([<br>
 new boutton("boutton")<br>
])<br>
.buildIn(thorium.conf.id) // si la configuration de thorium est respectée<br>
.buildIn(document.body) // pour générer ou l'on veux , par exemple ici dans le body.<br>
</code>
Ici , on définis l'interface générale , elle ne peut être définie qu'une seule fois.
Le code ci dessus produira un boutton dans le body ou la racine de l'app si conf est respectée.