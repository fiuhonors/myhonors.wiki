* Tabs, not spaces
* 80 character limit per line
* Multi-line statements
  * `if` statements
    * Subsequent lines after `if` statements must be indented with one tab.
    * `if` statement operators like `&&` should "end" the lines of a multi line if statement to prevent ASI (Automatic Semicolon Insertion by Javascript).
  * `var` statements
    * Subsequent lines after `var` statements must align/pass the primary line's `=` operator then be tabbed once.
    * Any operators should be placed at end of line to prevent ASI.

Angular Services
* `$$` denotes publicly accessible properties that should be avoided to be accessed unless you specifically know what you are doing (a service that inherits and overrides such properties of a base service). Usually, such changes should stay confined to one module! Editing `$$` properties outside of a module is HEAVILY not recommended.
* `_` before functions denote that such functions are helper functions that exist only within the scope of a Service.
* ngDoc document every method, helper function and service itself. Consult existing services with ngDocs for examples.
* use ES6 constructor syntax for promises