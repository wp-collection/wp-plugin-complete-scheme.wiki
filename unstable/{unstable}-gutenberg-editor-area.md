Do you like this project? Good! Remember to encourage us in this: <b>click on the ★ above this page and follow</b>

---



# The Gutenberg Editor Area

Being purists, minimalists, we didn't want super libraries to manage elements in wordpress, because it's so close to php and web 2.0. For that we preferred to use the standard plain wp libs, which we appreciated and granted us the ability to have easy customizable prototypes ... At least as a compromise, given that, behind our every mistake, almost surprisingly ... there was debugging react (ooook).

However:

- *Do You need to study React*? **NO!**
- *Do You need a JSX for make this*? **NO!**

All wp libs will bridge all your ideas. Just need to make more pre-selected material produced and to use. This manual will explain how we did it. in a very short time:

- We make load a shortcut wp lib inside a file whit a constants;
- We make a switch loop for use it in pre-builded concept (prototype);
- We use it in normal block js and calling all prototypes how a simple function;

Let's take a look under the hood!



## - inside the folder for gutenberg

As we anticipated, the gutenberg section is divided between the plugin and the editor.
Editor elements are loaded from the [index_gutenberg_blocks.php](https://github.com/wordpress-projects-station/wp-plugin-complete-scheme/blob/unstable/the-plugin-scheme/required/gutenberg-editor/index_gutenberg_blocks.php) file

We can practically see that in these first three lines:

```php
/: init blocks generators
wp_enqueue_script( ...  .'gutenberg-init.js', ... );
wp_enqueue_script( ...  .'gutenberg-prototyper.js', ... );
wp_enqueue_script( ...  .'gutenberg-richcollection.js', ... );
```

Only after have another scripts and css.

What's up? It's simple... That first 3 files are respectively:

- the variables of the wordpress libraries are global and will then be read by each script that follows that file

- then comes the turn for the method with which we will save the preconstructed blocks components maked with the worpdress libraries.

- in end have the gutenberg rich text bar expansions, so you won't be satisfied with just bold or italic

Immediately after we will queue the created blocks (which here all start with demo- and end with an obvious nameofblock.js) and then the general css that tries to correct the various adjustments necessary to the new features. We recommend that you build extra css for your stuff and add a specific one for alignments, present in [this extra repository asset](https://github.com/wordpress-projects-station/wp-gutenberg-boxalign-css/blob/unstable/boxaligns.css).

We remind you that each block has many comments, left purposely as a source of general study with which to deepen the topics covered but, I know ... you want to understand more .... and you want it now.

Let's get it inside.

### - the gutenberg-init.js : *a libs shortcuts*

We said in the [file gutenberg-init.js](https://github.com/wordpress-projects-station/wp-plugin-complete-scheme/blob/unstable/the-plugin-scheme/required/gutenberg-editor/js/gutenberg-init.js) have all vars, but being more specific they are the first shortcut from "wordpress library" to "get it quickly". Example without shortcuts:

```js
wp.element.createElement ( wp.components.Card ,{},[ wp.element.createElement ( wp.components.CardHeader ,{...}, otherparams), otherwpcomponentsblablabla ])
```

with a shortends:

```js
const __ = wp.element.createElement
const _card = wp.components.Card
const _card_title = wp.components.CardHeader

__ ( _card ,{},[ __ ( _card_title ,{...},params), nesteds ])
```

really better respect the to mutch complicated original declarations.

The assempling of all of this components (exemple tha parts of "card") ,  it's what happens to every function inside the _prototyper_. 

### - into the gutenberg-prototyper.js : *build a prototype*

The [prototyper](https://github.com/wordpress-projects-station/wp-plugin-complete-scheme/blob/unstable/the-plugin-scheme/required/gutenberg-editor/js/gutenberg-prototyper.js) has the specific goal of saving a complex constructs made with shortcuts to recall them, in an simple and easily comprehensible way, inside a block (any demo-blablabla.js).

So: **A prototype isn't a block... it's a pre assembled component.**

It succeeds thanks to a small switch. A very simple trick. The logic is very simple: "Save the name of the component created and call it with a string from the function."

Let's see to practice.

INSIDE PROTOTYPER:

```js
case 'hello-world' :

    return  __ ( 'div',{ className:'helloworld' },[
                __ ('h1',{},params.title),
                __ ('p',{},params.text),
                nested
            ])
```

INSIDE A BLOCK JS:

```js
make('hello-world',{title:'hello',text:'this is an exemple'},[
    other make ..., ..., ...,
])
```

> note: It is easy to see that it is a simple case but you can imagine the usefulness of this thing in very advanced cases. Where every elements have more sub structure and ripetitions, buttons, selectors, div  and a lot of components inside. Now multply it for all components in a panel... can you imaginate it without this shortcuts?

Ok, each element of *__* and make is nestable at will.

Notice that the parameters are directly linked by make.

So if, in a block you sentence *"make ('test', {onClick: message=>{ alert (message) })"* passing directly "message" into prototyper, probably, that would work; but it's often better to set up an intermediary. Here is a simple exemple:

> *A little warning*: **Remember that it is a very bad thing to mix the two creators**. Use the double underscore inside the prototyper and call it with make only inside the js blocks. In short: make your complicated prototype with __ and save it inside the prototyper switch. Call that from make(xxx).

INSIDE PROTOTYPER LOOP:

```js
case 'radiotest' :

    var myone = params.actual=='foo'?'ONE-IS-ACTIVE':'ONE'
    var mytwo = params.actual=='bar'?'TWO-IS-ACTIVE':'TWO'

    return __ ( _ui_radiobox, {
                selected: params.actual,
                options: [
                    { label: myone , value: 'foo' },
                    { label: mytwo , value: 'bar' },
                ],
                onChange: data => params.update(data)
           })
```

INSIDE THE BLOCK:

```js
make('radiotest',{
    actual:'foo', update: data => attributes.setAttribute{{ actual:data }}
})
```

This makes it easier to build complex semantics, write a modificator before native functions, change vars, and get all via actuator outside prototyper as for switching between onChange (native) and update (a standardized invented intermediary function).

It's beautiful right? A complex thing becomes a name that prints what it takes. 

### - Make custom your blocks : *use the prototypes*

There are already some "demo-" blocks, we have called them specifically so because they are valid examples but they remain such. To advance you will need to create your own for your plugin. Let's see how.

To build a block create a new js in *./required/gutenberg-editor/js/*, for exemple a *"demo-hello-world.js"* and populate it with:

```js
recordblock(
    'the-plugin-scheme/demo-hello-world',{

        title: "HELLO WORLD!",
        icon: 'superhero-alt',
        category: 'scheme-blocks',
        description: 'A demo of simple block.',
		example: {},

        // attributes: { },

        edit: props => { return([

            make( 'name_of_prototype_or_html_tag' , {
                ... your properties attributes
            },[
                ... and other nested
            ])

        ])},

        save: props => { return (

            make( 'name_of_prototype_or_html_tag' , {
                ...and other props
            },[
                ...and other nested
            ])

        )},

    });
```

It's obvious that this is the most basic scheme you can have and that the prototyper will give an error on that demo... However, we will need to understand that:

- Whit make we can call every prototype we needs. Technically we can create a prototype directly inside it whit shortcut "__" . 

- The *"recordblock"* is a shortcut that will register the block managed by *"the-plugin-scheme"* which will have the name *"demo-hello-world"*. On the editor menu of gutenberg, under the category registered with the slug *"scheme-blocks"* will appear a [dash icon](https://developer.wordpress.org/resource/dashicons/#superhero-alt) *"superhero-alt"* with a label (the title of block) *"HELLO WORLD!"*. The description, appear on the sidebar editor (whit, again, icon and title).

- *"example"* make a preview of block in gutenberg menu.

- We can observe "the attributes of the block" ([I suggest reading this article](https://reaktiv.co/blog/gutenberg-attributes/))... They are no longer a mandatory element. 

  Basically, if you haven't particular needs or don't need a default value, each attribute can be define it directly in the element creation. You don't need to declaration nothing in the head. *This is true for all, except for the RichText (edit-texts in prototyper)... which, for reasons unknown to us, needs to ALWAYS define*, that its content is a string or gutenberg not read its contents inside the editor. A complex usage example is within the block:  [demo-usingproperties.js](https://github.com/wordpress-projects-station/wp-plugin-complete-scheme/blob/unstable/the-plugin-scheme/required/gutenberg-editor/js/demo-usingproperties.js#L44-L87)

- Then we see the "edit" function object that creates the editable block in the editor. We, here, will use the prototyper or the classes directly to prototype something (we'll see later)

- We can see the "save", similar to first but it's the "final version of saved html output"

> warning: "save:" function not accept return with array;

The list of each element present in the prototyper [is here]({unstable}-prototype-elements-list). **We remind you**, because maybe you didn't notice that **prototypes aren't the blocks ... but part of them**. For example ...

*how can i add on [inspector an elements](https://github.com/wordpress-projects-station/wp-plugin-complete-scheme/blob/unstable/the-plugin-scheme/required/gutenberg-editor/js/demo-toolbar-boxes.js#L28-L219)?*

```js
make('inspector',[

    make('inspector-container','— MY TITLE!',[

        make('inspector-group --wide',[
            ... contents
        ]),

        ... contents

    ]),

    ... contents

])
```

*and how can i add a ui? exemple... a color picker?*

```js
make('inspector-tab',{
    label:' ➜ open color picking',
    icon: props.attributes.demo_css_color,
},[
    make('ui-color-picker',{
        disableAlpha: false,
        value: props.attributes.demo_css_color,
        defaultValue: '#000000',
        onChangeComplete: refresh => {props.setAttributes({demo_css_color:refresh.hex})}
    })
])
```

*and a [toolbar for a box](https://github.com/wordpress-projects-station/wp-plugin-complete-scheme/blob/unstable/the-plugin-scheme/required/gutenberg-editor/js/demo-toolbar-boxes.js#L28-L219)?*

```js
make('toolbar',[

    make('toolbar-group',[
        ... contents
    ]),

    ... contents

])
```

*and how would you use a modificable text (richtext) [texteditor](https://github.com/wordpress-projects-station/wp-plugin-complete-scheme/blob/unstable/the-plugin-scheme/required/gutenberg-editor/js/demo-basic.js#L32-L41)?*

```js
make('edit-texts',{

    tag: 'p',
    breck: 'br',
    class: 'mydemoclasses',
    formats: [ 'core/bold', 'core/italic', other ],
    placeholder: 'type anything here',
    value: props.attributes.demo_text,
    update: data => { props.setAttributes( { demo_text: data } ) },

})
```

At this poit you have two shured questions:

- and how can i add [prototypes]({unstable}-made-custom-prototypes)?

- and how can i add elments on [text richeditor toolbar](https://github.com/wordpress-projects-station/wp-plugin-complete-scheme/blob/unstable/the-plugin-scheme/required/gutenberg-editor/js/demo-toolbar-texts.js#L1-L150)?

I suggest to expand your notions for make custom prototypes. In alternative:

When you use a *edit-texts* we add a toolbar in automatic and set inside the formats but for expand it, for exemple whit a underline ([see this exemple](https://github.com/wordpress-projects-station/wp-plugin-complete-scheme/blob/unstable/the-plugin-scheme/required/gutenberg-editor/js/demo-toolbar-texts.js#L8-L40)), you need make a collection of modificator. [See next post]({unstable}-expand-richtext).
