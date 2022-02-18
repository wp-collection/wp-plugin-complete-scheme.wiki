Do you like this project? Good! Remember to encourage us in this: <b>click on the ★ above this page and follow</b>

---

# Prototyper elements :

---

!!! WARNING !!! THIS FILE IS IN UPDATE AND IS COMPLETELY WRONG! YOU SEE A WRONG FILE! PLEASE, WAIT 2H


Very briefly: This is the list of what we have done so far as usable prototypes.

All voice is on: [gutenberg-prototyper.js](https://github.com/wordpress-projects-station/wp-plugin-complete-scheme/blob/unstable/the-plugin-scheme/required/gutenberg-editor/js/gutenberg-prototyper.js) and used in all [demo blocks](https://github.com/wordpress-projects-station/wp-plugin-complete-scheme/tree/unstable/the-plugin-scheme/required/gutenberg-editor/js).

Every prototype in list, exluded wp-interface, have a className, style, id. If you want you can -obviusly- expand whit extra css/html paramas in native file js.

> Soon we will put the representative images (we understand that it is difficult without). It is a provisional list, it will be updated and correlated. 


<br>

**- editor**<br>generete the editor block, it's good role use it for open your main block content.

```js
make('editor', [ ... ]),
```

<br>

**- toolbar**<br>

generete main toolbar section. without you can make it.

```js
make('toolbar',[ ... ]),
```

<br>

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

<br>

**- inspector**<br>open an inspector section. without you can make it.

```js
make('inspector',[ ... ]),
```

**- inspector-container**<br>generete a main group of inspector. It's a good role use it at least once<br>

```js
make('inspector-container','YOUR TITLE:',[ ... ]),
```

**- inspector-banner**<br>simple wided image load inside inspector.

```js
make('inspector-banner',{src:'https://....jpg'}),
```

**- inspector-group**<br>a group of standard aligned elments<br>

```js
make('inspector-group --TYPEOFLAYOUT',[ ... ]),
```

  inspector-group **--aligned**<br>  it's inline elements layout;<br>  inspector-group **--justified**<br>  a group whit justified elements;<br>  inspector-group **--wide**<br>  a group with wided (a line by line) elements;<br>

**- inspector-grid-2, 3, 4, 5, 6**<br>make a group with in grid elements

```js
make('inspector-grid-4',[
    make('span', ... ),
    make('span', ... ),
    make('span', ... ),
    make('span', ... ),
    ...
]),
```

**- inspector-card**<br>make a card with contents

```js
  make('inspector-card','my card header',[ ... ]),
```

**- inspector-flagbox**<br>make a flag with a message

```js
make('inspector-flagbox',{
    hexcolor:'#f3f4f5',
    icon:'info',
    message: 'this is info demo message',
}),
```

**- inspector-tab**<br>make a hide/show tab content

```js
make('inspector-tab',{
    label:' ➜ open color picking',
    icon: props.attributes.css_textcolor,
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

<br>

**- nesting-group**<br>Similar to original gutenberg appender (the +). but customizable. without you can make it.<br>

```js
make('nesting-group',{
    // extra params:
    // template:[ [ 'core/heading', { placeholder: 'Test Title' } ], ... ],
    // allowedBlocks:['core/columns','core/heading']
}),
```

**- edit-texts**<br>open a rich text customizable section.<br>

```js
make('edit-texts',{
    tagName: 'p',
    allowedFormats: [yourformats],
    placeholder:'type anything here',
    value: props.attributes.demo_text,
    onChange: data => props.setAttributes( { demo_text: data } ) }
}),
```

<br>

All Ui elements is an explicative type of button<br>

**- ui-textarea**

```js
make('ui-textarea',{}),
```

**- ui-aligner**

```js
make('ui-aligner',{
    value: props.attributes.css_textalign,
    onChange: data => props.setAttributes( { css_textalign: data }),
}),
```

**- ui-btn-group**

```js
make('ui-btn-group',[ OTHER BUTTONS ]),
```

**- ui-button**

```js
make('ui-button',{
    label:"this is classic button!",
    onClick: () => alert('hello!')
}),
```

**- ui-button --featuredimage**

```js
make('ui-button --featuredimage',{
    label:"this is featured image button!",
    onClick: () => alert('demo')
}),
```

**- ui-button --iconic**

```js
make('ui-button --iconic',{
    icon: 'star-empty',
    value: 'first',
    className: props.attributes.test_selected!='first'?'':'is-active',
    onClick: () => props.setAttributes({ test_selected:'first' })
}),
```

**- ui-checkbox**

```js
make('ui-checkbox',{
    label:"demo check true false",
    // help:'if is visible or not (demo)', not raccomended
    checked: false,
    onClick: status =>{ props.setAttributes({ demo_value:!!props.attributes.demo_value })}
}),
```

**- ui-radiobox**

```js
make('ui-radiobox',{
    selected: 'one',
    options: [
        { label: '- like one', value: 'one' },
        { label: '- like other', value: 'two' },
        { label: '- like anywone', value: 'three' },
    ],
    onChange: data => props.setAttributes({ actual_value: data })
}),
```

**- ui-range**

```js
make('ui-range',{
    label:"ranged [50/50]",
    value: props.attributes.demo_value,
    min:-50,
    max:50,
    step:0.2,
    marks:[
        { value: -50, label: 'min' },
        { value: 0, label: '--', },
        { value: 50, label: 'max', },
    ],
    onChange: data => props.setAttributes({ demo_value: data })
}),
```

**- ui-range-compact**

```js
make('ui-range-compact',{
    // equal range
}),
```

**- ui-selectbox**

```js
make('ui-selectbox',{
    label: "Font size",
    value: props.attributes.demo_value,
    multiple:false,
    options: [
        { label: 'Big', value: '300' },
        { label: 'Medium', value: '100' },
        { label: 'Small', value: '50' }],
    onChange: data => props.setAttributes({ demo_value: data })
}),
```

**- ui-togglebox**

```js
make('ui-togglebox',{
    label: 'my label',
    value: 'm',
    opts:[
        { value: 's', label: 'S' },
        { value: 'm', label: 'M' },
        { value: 'l', label: 'L' }
    ]
}),
```

**- ui-switchbox**

```js
make('ui-switchbox',{
    status:false,
    update : data => props.setAttributes({ data_your_status:!!data })
}),
```

**- ui-color-picker**

```js
make('ui-color-picker',{
    disableAlpha: false,
    value: props.attributes.demo_hex_color,
    defaultValue: '#000000',
    onChangeComplete: data => props.setAttributes({ demo_hex_color: data.hex})
}),
```

**- ui-color-palette**

```js
make('ui-color-palette',{
    colors: [
        { name: 'black', color: '#202020' },
        { name: 'white', color: '#ffffff' },
        { name: 'red', color: '#ff1212' },
        ...
    ],
    onChange: data => props.setAttributes({ demo_hex_color: data})
})
```

**- ui-positioner**

```js
make('ui-positioner',{
    setPositionType: data => {props.setAttributes({ css_position_type: data })},
    setPositionCoord: data => {props.setAttributes({ css_position_coord: data })},
    actualCoord: props.attributes.css_position_coord,
    actualType: props.attributes.css_position_type,
}),
```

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

**- ui-background**

```js
make('ui-background',{
    reset: () => props.setAttributes({ css_bkgimage_url:'' }),
    setCover: () => props.setAttributes({ css_bkgimage_cover:!props.attributes.css_bkgimage_cover }),
    setRepeat: () => props.setAttributes({ css_bkgimage_repeat:!props.attributes.css_bkgimage_repeat }),
    setPosition: pos => props.setAttributes({ css_bkgimage_position: pos }),
    setMedia: media => props.setAttributes({ css_bkgimage_url: media.url, css_bkgimage_id:media.id }),
    iscover: props.attributes.css_bkgimage_cover,
    isrepeat: props.attributes.css_bkgimage_repeat,
    coord: props.attributes.css_bkgimage_position,
    url: props.attributes.css_bkgimage_url,
    id: props.attributes.css_bkgimage_id
})
```

**- ui-dropdown**

```js
make( 'ui-dropdown', {
    icon:'editor-insertmore',
    label:'more'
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
