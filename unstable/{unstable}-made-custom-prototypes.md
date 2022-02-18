Do you like this project? <b>click on the ★ on this page</b>

---

# Create your prototypes

We study how make a block whit prototypes [here]({unstable}-gutenberg-editor-area), but: "how can i made a custom prototypes?".

For make a new prototype from stretch we can test it directly inside a block with all lib shortcuts (or without):

```js
recordblock(
    'the-plugin-scheme/demo-hello-world',{

        title: "HELLO WORLD!",
        icon: 'superhero-alt',
        category: 'scheme-blocks',
        description: 'A demo of simple block.',
		example: {},
        
        // in this case we want a "default", so, declare a attribute
        attributes: { 
            css_hide_box:{ default: false }
        },

        edit: props => { return([

            __ ( 'div' , {className:'wp-block-prototyped'},[
                __ ( 'div' , {
                    style : { 'display': attributes.css_hide_box?'none':'block'},
                    onClick: () => attributes.setAttribute({css_hide_box:!attributes.css_hide_box})
                },'helloooo')
            ])

        ])},

        save: props => { return (

            __( 'div' , { style : { 'display': attributes.css_hide_box?'none':'block'} },'helloooo')

        )},

    });
```

From the example we can see many things... First of all that made a shortcut `make('hideshow', ... )` is aesthetically more understandable, for example the div with class wp-block-prototyped is already replaceable by an existent good prototype `make('editor', [ contents ])`. In addiction that it would be better to build an *intermediary* for the values and the action to build something logically acceptable.

Move it into prototyper switch:
```js
case 'hideshow' :

    return __ ( 'div', _blockdata({
                className:'my-box-hide-show',
                style:{ 'display': params.status?'none':'block'},
                onClick: () => params.update(!params.status)
           }),nested) 
```

***Yep! we not repeated "wp-block-prototyped"... because it's another prototype and all prototype is nestable! ;)***

The status is now passed by click, and we can mod it when we need.  Update is a simple invented intermediary function.

Now we preview a final block construction :

```js
recordblock(
    'the-plugin-scheme/demo-hello-world',{

        title: "HELLO WORLD!",
        icon: 'superhero-alt',
        category: 'scheme-blocks',
        description: 'A demo of simple block.',
		example: {},

        attributes: { 
            box_status:{ default: false }
        },

        edit: props => { return([

            make( 'editor' , [

                make( 'hideshow', {
                    status : attributes.box_status,
                    update: data => attributes.setAttribute({box_status:data})
                }, 'helloooo' )

            ])

        ])},

        save: props => { return (

            make( 'hideshow',{ style:{ 'display':params.visibility?'none':'block'} },[ 
                make( 'p', {saved:true}, 'helloooo')
            ])

        )},

    });
```

all done! (or you want expand it with an icon? it's your turn.
