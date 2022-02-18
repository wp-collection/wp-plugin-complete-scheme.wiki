Do you like this project? Good! Remember to encourage us in this: <b>click on the ★ above this page and follow</b>

---

# Prototyper elements :

---

!!! WARNING !!! THIS FILE IS IN UPDATE AND IS COMPLETELY WRONG! YOU SEE A WRONG FILE! PLEASE, WAIT 2H


Very briefly: This is the list of what we have done so far as usable prototypes.

All voice is on: [gutenberg-prototyper.js](https://github.com/wordpress-projects-station/wp-plugin-complete-scheme/blob/unstable/the-plugin-scheme/required/gutenberg-editor/js/gutenberg-prototyper.js) and used in all [demo blocks](https://github.com/wordpress-projects-station/wp-plugin-complete-scheme/tree/unstable/the-plugin-scheme/required/gutenberg-editor/js).

Every prototype in list, exluded wp-interface, have a className, style, id. If you want you can -obviusly- expand whit extra css/html paramas in native file js.

Remember: value and update, where you see that, are requireds. All commented values is optionals.

> Soon we will put the representative images (we understand that it is difficult without). It is a provisional list, it will be updated and correlated. 


<br><br>

**- editor**<br>generete the editor block, it's good role use it for open your main block content.

```js
make('editor', [ ... ]),
```

<br><br>

**- toolbar**<br>

generete main toolbar section. without you can make it.

```js
make('toolbar',[ ... ]),
```

<br><br>

**- toolbar-group**<br>

generete a group inside toolbar. it's a good role use it at least once

```js
make('toolbar-group',[ ... ]),
```

**- toolbar-tab**<br>generete a drop group with icon

```js
make('toolbar-tab',{
  icon:'color-picker'
},[
  ...
]),
```

<br><br>

**- inspector**<br>open an inspector section. without you can make it.

```js
make('inspector',[ ... ]),
```

<br>

**- inspector-container**<br>generete a main group of inspector. It's a good role use it at least once<br>

```js
make('inspector-container','YOUR TITLE:',[ ... ]),
```

<br>

**- inspector-banner**<br>simple wided image load inside inspector.

```js
make('inspector-banner',{src:'https://....jpg'}),
```

<br>

**- inspector-group**<br>a group of standard aligned elments<br>

```js
make('inspector-group --TYPEOFLAYOUT',[ ... ]),
```

  inspector-group **--aligned**<br>  it's inline elements layout;<br>  inspector-group **--justified**<br>  a group whit justified elements;<br>  inspector-group **--wide**<br>  a group with wided (a line by line) elements;<br>

<br>

**- inspector-grid-2, 3, 4, 5, 6**<br>make a group with in grid elements

```js
make('inspector-grid-4',[
    ..., ..., ..., ..., and more
]),
```

<br>

**- inspector-card**<br>make a card with contents

```js
  make('inspector-card','my card header',[ ... ]),
```

<br>

**- inspector-flagbox**<br>make a flag with a message

```js
make('inspector-flagbox',{
    icon:'info',
    hexcolor:'#f3f4f5',
    message: 'this is info demo message',
}),
```

<br>

**- inspector-tab**<br>make a hide/show tab content

icon: accept url of backgrounds

```js

// texticon: '✪',
// override other types icons for an unicode symbol

// icon; accept other types icons for an unicode symbol
// override other types icons for an unicode symbol


make('inspector-tab',{
    label:' ➜ open color picking',
    icon: 'http_url_of_backgrounds' | 'hex_color',
},[ 
    ...
]),
```

<br>

**- split** or **====**<br>make hard line from left to right in inspector and toolbars

```js
make('===='),
```

**- space** or **----**<br>make a spaced dashed line in inspector and toolbars<br>

```js
make('----'),
```

<br><br>

**- nesting-group**<br>Similar to original gutenberg appender (the +). but customizable. without you can make it.<br>

formats is required in edit.

```js
make('nesting-group',{
    formats: 'all' | [ ['core/columns'],[ 'core/heading', { placeholder: 'Test Title' } ], ... ],
}),
```

<br><br>

**- edit-texts**<br>open a rich text customizable section.<br>

tag is required.

```js
make('edit-texts',{
    tag: 'main_html_tag',
//  break: 'new_element_tag',
//  unspace: true  | false,
//  formats: 'all' | ['core/columns' ,'core/heading', ...],
//  placeholder:'type anything here',
    value: props.attributes.prop,
    update: data => props.setAttributes( { prop: data } ) }
}),
```

<br><br>

All Ui elements is an explicative type of button<br>

**- ui-textarea**

```js
make('ui-textarea',{
//  placeholder: 'write anything here',
    value: props.attributes.prop,
    update: data => props.setAttributes( { prop: data } )
}),
```

<br>

**- ui-aligner**

```js
make('ui-aligner',{
    value: 'left',
    update: data => props.setAttributes( { prop: data }),
}),
```

<br>

**- ui-btn-group**

```js
make('ui-btn-group',[ OTHER BUTTONS ]),
```

<br>

**- ui-button**

Button result depend want you want do. It's a trigger. we suggest to start to this and make new prototypes for you intents, infact: data... it's an empty event.

```js
make('ui-button',{
//  icon: 'name_of_dash_icon',
//  label: 'a classic button',
    value: props.attributes.prop,
    update: data => {alert('hello world!'), conole.log(data)}
}),
```

<br>

**- ui-featuredimage**

It's a demo concept not tested. Displays the button for post covers. An object should return with the image selected in the gallery inside.

```js
make('ui-featuredimage',{
    update: data =>  {alert('hello world!'), conole.log(data)}
}),
```

<br>

**- ui-checkbox**

```js
make('ui-checkbox',{
//  label:"demo check true false",
//  help:'if is visible or not (demo)', not raccomended
    checked: bool,
    update: data =>{ props.setAttributes({ prop:data })}
}),
```

<br>

**- ui-radiobox**

```js
make('ui-radiobox',{
    value: a_list_value,
    list: [
        { label: '- like one', value: 'one' },
        { label: '- like other', value: 'two' },
        { label: '- like anywone', value: 'three' },
    ],
    update: data => props.setAttributes({ prop: data })
}),
```

<br>

**- ui-range**

```js
make('ui-range',{
//  label:"ranged [50/50]",
    value: number,
    min:-50,
    max:50,
//  step:0.2,
//  list:[
//      { value: -50, label: 'min' },
//      { value: 0, label: '--', },
//      { value: 50, label: 'max', },
//  ],
    update: data => props.setAttributes({ prop: data })
}),
```

<br>

**- ui-range-compact**

```js
make('ui-range-compact',{
    // equal of range, but label result inline in inspector
}),
```

<br>

**- ui-selectbox**

```js
make('ui-selectbox',{
//  label: "Font size",
//  multiple: false | true | prop,
    value: a_list_value,
    list: [
        { label: 'Big', value: '300' },
        { label: 'Medium', value: '100' },
        { label: 'Small', value: '50' }
    ],
    update: data => props.setAttributes({ prop: data })
}),
```

<br>

**- ui-togglebox**

```js
make('ui-togglebox',{
//  label: 'my label',
    value: a_list_value,
    list:[
        { label: 'S', value: 's' },
        { label: 'M', value: 'm' },
        { label: 'L', value: 'l' }
    ],
    update: data => props.setAttributes({ prop: data })

}),
```

<br>

**- ui-switchbox**

```js
make('ui-switchbox',{
    status: bool,
    update : data => props.setAttributes({ prop: data })
}),
```

<br>

**- ui-color-picker**

```js
make('ui-color-picker',{
//  alpha: bool,
//  default: hex_string,
    value: hex_string,
    onChangeComplete: data => props.setAttributes({ prop: data})
}),
```

<br>

**- ui-color-palette**

```js
make('ui-color-palette',{
    colors: [
        { name: 'black', color: '#202020' },
        { name: 'white', color: '#ffffff' },
        { name: 'other', color: '#ff1212' },
        ...
    ],
    update: data => props.setAttributes({ prop: data})
})
```

<br>

**- ui-positioner**

```js
make('ui-positioner',{
    update_type: data => {props.setAttributes({ css_position_type: data })},
    update_coord: data => {props.setAttributes({ css_position_coord: data })},
    coord: props.attributes.css_position_coord,
    type: props.attributes.css_position_type,
}),
```

<br>

**- ui-setmargins**

```js
make('ui-setmargins', {
    top: props.attributes.css_margin_top,
    right: props.attributes.css_margin_right,
    bottom:props.attributes.css_margin_bottom,
    left:props.attributes.css_margin_left,
    update: (dir,px,shorthand) => {
        props.setAttributes({['css_margin_'+dir]:px})
        props.setAttributes({ css_margins:shorthand })
    }
}),
```

<br>

**- ui-background**

```js
make('ui-background',{
    reset: () => props.setAttributes({ css_bkgimage_url:'' }),
    update_cover: () => props.setAttributes({ css_bkgimage_cover:!props.attributes.css_bkgimage_cover }),
    update_repeat: () => props.setAttributes({ css_bkgimage_repeat:!props.attributes.css_bkgimage_repeat }),
    update_position: pos => props.setAttributes({ css_bkgimage_position: pos }),
    update_media: media => props.setAttributes({ css_bkgimage_url: media.url, css_bkgimage_id:media.id }),
    iscover: props.attributes.css_bkgimage_cover,
    isrepeat: props.attributes.css_bkgimage_repeat,
    coord: props.attributes.css_bkgimage_position,
    url: props.attributes.css_bkgimage_url,
    id: props.attributes.css_bkgimage_id
})
```

<br>

**- ui-dropdown**

```js
make( 'ui-dropdown', {
    icon: a_dash_icon,
    label: a_string 
},[
    [
        { title: 'Up', icon: 'arrow-up', onClick: () => alert( 'up' )},
        { title: 'Right', icon: 'arrow-right', onClick: () => alert( 'right' )}
    ],
    [
        { title: 'Down', icon: 'arrow-down', onClick: () => alert( 'down' ) },
        { title: 'Left', icon: 'arrow-left', onClick: () => alert( 'left' ),}
    ],
]),
```

<br>

*the final note:*

- remember that when you pass an html element to the prototyper, it generates that element directly.

```js
make( 'div', {props},[nesteds]),
```

- to save any element remember to insert the saved: true attribute in the save function.

```js
make( 'div', {saved:true, ...other props},[nesteds]),
```
