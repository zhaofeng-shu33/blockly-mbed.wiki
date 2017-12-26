Without further notafication, the root path is at the project top level path.

We assume you name your new block as "my_new_block", saved in file "./blocks/new_block_collection.js", add the following code to _new_block_collection.js_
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
