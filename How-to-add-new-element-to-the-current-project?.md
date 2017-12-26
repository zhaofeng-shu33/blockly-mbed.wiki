Without further notafication, the root path is at the project top level path.

We assume you name your new block as "my_new_block". 
1. Firstly, create a file "./blocks/new_block_collection.js", add the following code to the newly created _new_block_collection.js_
```JavaScript
'use strict';
goog.provide('Blockly.Blocks.new_block_collection');
goog.require('Blockly.Blocks');
Blockly.Blocks['my_new_block'] = {
  init: function() {
    this.setColour(230);//HSV hue value
    this.setTooltip("");
    this.setHelpUrl("");
  }
};
```
2. Secondly, create a file "./generators/mbed/new_block_collection.js", add the following code to the newly created 
 _new_block_collection.js_
```JavaScript
'use strict';
goog.provide('Blockly.mbed.new_block_collection');
goog.require('Blockly.mbed');
Blockly.mbed['my_new_block'] = function(block) {
  return "Hello, this is my first new block!\n"
};
```
3. Finally, add some codes to "./index_debug.html".

Within the &lt;head&gt; tag, add:
```HTML
<script src="./blocks/new_block_collection.js"></script>
<script src="./generators/mbed/new_block_collection.js"></script>
```

Within the &lt;xml&gt; tag, add:
```XML
  <category id="catNewBlock" name="NewBlock">
    <block type="my_new_block"></block>
  </category>
```