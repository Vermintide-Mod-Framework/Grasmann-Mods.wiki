## Get SimpleUI mod

`local simple_ui = get_mod("SimpleUI")`

***

# Windows

## Create a window

> name : string, position : table{widht, height}, size : table{width, height}

`local window = simple_ui:create_window(name, position, size)`

_Creates a new window and returns the window instance._

## Initialize a window

`window:init()`

_Finishes initialization of a new window. Execute after adding all controls._

## Destroy window

`window:destroy()`

_Destroys the window._

## Bring window to front

`window:bring_to_front()`

_Set the window as the active window._

## Check if window has focus

`window:has_focus()`

_Returns true if the window currently has the focus._

## Window Events

`window.on_init = function(self) end`

`window.on_focus = function(self) end`

`window.on_unfocus = function(self) end`

`window.on_hover = function(self, cursor) end`

> cursor : table{x, y}

`window.on_hover_enter = function(self) end`

`window.on_hover_exit = function(self) end`

`window.on_click = function(self, position) end`

> position : table{x, y}

`window.on_release = function(self, position) end`

> position : table{x, y}

`window.before_update = function(self) end`

`window.after_update = function(self) end`

`window.on_dragged = function(self) end`

`window.on_resize = function(self) end`

`window.before_destroy = function(self) end`

***

# Widgets

## Common Events

_All widgets share these events._

`widget.on_init = function(self) end`

`widget.on_click = function(self) end`

`widget.on_hover = function(self) end`

`widget.before_update = function(self) end`

`widget.after_update = function(self) end`

## Anchor styles

* bottom_left
* middle_bottom
* bottom_right
* center_left
* fill
* center_right
* top_left
* middle_top
* top_right

***

## Title bar

### Create title bar ( supports drag and drop movement )

> name : string, text : string, height : number, params : table

`local title = window:create_title(name, [text, height, params])`

_Creates a title bar widget for the window and returns the widget instance._

### Title bar Events

`title.before_drag = function(self) end`

`title.on_drag = function(self) end`

`title.after_drag = function(self) end`

***

## Close button

### Create a close button

> name : string, params : table

`local close_button = window:create_close_button(name, [params])`

_Creates a close button for the window and returns the widget instance._

***

## Label

### Create a label

> name : string, position : table{widht, height}, size : table{width, height}, anchor : string, text : string

`local label = window:create_label(name, position, size, [anchor, text])`

_Creates a label in the window and returns the widget instance._

***

## Button

### Create a button

> name : string, position : table{widht, height}, size : table{width, height}, anchor : string, text : string, params : table

`local button = window:create_button(name, position, size, [anchor, text, params])`

_Creates a button in the window and returns the widget instance._

***

## Textbox

### Create a textbox

> name : string, position : table{widht, height}, size : table{width, height}, anchor : string, text : string, params : table

`local textbox = window:create_textbox(name, position, size, [anchor, text, placeholder, params])`

_Create a textbox in the window and returns the widget instance._

### Textbox Events

`textbox.on_text_changed = function(self) end`

***

## Checkbox

### Create a checkbox

> name : string, position : table{widht, height}, size : table{width, height}, anchor : string, text : string, value : boolean, params : table

`local checkbox = window:create_checkbox(name, position, size, [anchor, text, value, params])`

_Creates a checkbox in the window and returns the widget instance._

### Toggle a checkbox

`checkbox:toggle()`

_Toggles the state of the checkbox._

### Checkbox Events

`checkbox.on_value_changed = function(self) end`

***

## Dropdown

### Create a dropdown box

> name : string, position : table{widht, height}, size : table{width, height}, anchor : string, options : table{["text"] = value}, params : table, selected_index : number, show_items_num : number

`local dropdown = window:create_dropdown(name, position, size, [anchor, options, params, selected_index, show_items_num])`

_Creates a dropdown box in the window and returns the widget instance._

### Select an index

> index : number

`dropdown:select_index(index)`

_Selects the index in the dropdown box._

### Dropdown Events

`dropdown.on_index_changed = function(self) end`