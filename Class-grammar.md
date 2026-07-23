We create a separate xcm file for each subsystem within a domain. Since the example Elevator Management domain consists of only one subsystem, the domain specifies only one xcm file.

Before we get to the class section, we specify the domain and subsystem of this xcm file.

```
domain Elevator Management, EVMAN
subsystem Elevator, ELEV 1-99
class Accessible Shaft Level
attributes
    Floor {I, R3}
    Shaft {I, R3}
    Bank {R3c}
    Stop requested : Boolean
--

```



```
// Classes
class_set = class_block*  // All classes in the subsystem
class_block = class_header ee_header? attr_block block_end
class_header = "class" SP class_name class_alias? import? EOL*
class_name = icaps_name
class_alias = ',' SP+ acword
import = SP+ '<import:' icaps_name '>' // Import marker and name of origin subsystem
class_name = icaps_name

// Attributes
attr_block = attr_header attribute+ // A set of attributes
attr_header = "attributes" EOL*
attribute = INDENT derived? attr_name (' : ' type_name)? (SP attr_tags)? default_value? EOL*
default_value = SP '=' SP dval
derived = '/'
attr_name = icaps_name
type_name = icaps_name
attr_tags = '{' attr_tag (',' SP attr_tag )* '}' // {I, I2, R29c} for example
attr_tag = itag / rtag
itag = '*'? 'I' ordinal? // Identifier number, both I and I1 mean the same thing, optional super identifier * symbol
rtag = 'O'? 'R' ordinal 'c'? // Relationship number and optional c constraint signifier

```