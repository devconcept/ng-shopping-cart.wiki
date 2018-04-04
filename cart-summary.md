## CartSummaryComponent

<span class="badge badge-warning">Component</span>

Renders a summary of the contents of the cart.

*@Input()*
 
#### **\[icon\]**

The url of an icon to show on the summary. Use this to replace the default icon which is an svg with the image of a shopping cart.

Type: `string`

#### **\[totalPlurals\]**

Type: `{ [k: string]: string }`

Default value: `{ '=0': 'No items', '=1': 'One item', 'other': '# items' }`

The component uses the `i18nPlural` pipe to translate the number of items of the cart according to locale rules using the ICU format. You can use this binding to internationalize you app or to change how values are converted into words.
