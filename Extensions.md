Extensions used by FLW3 editor allows you to add specific information and checks to certain nodes. This is very useful for documenting game specific node actions and editing events.

# Setup
Create a file with your choice, (preferably a game name as these are game specific) in the `Extensions` directory. The application will load the file and it will appear on the extensions list next time it is launched. 

# Structure
A file called `Example.yaml` is in the Extensions directory of this project. The structure of an entry is as follows:

```yaml
- name: Test
  type: 0
  subtype: 0
  node_values:
  - any
  - any
  - any
  - any
  labels:
    param_1: Parameter 1
    param_2: Parameter 2
    param_3: Parameter 3
    param_4: Parameter 4
  edits:
    param_1: false
    param_2: false
    param_3: false
    param_4: false
```
`name` - The name you are giving to the specific node, will show up on the node list. 

`type` - The type of the node. It may only be `LMS_EventNode` or `LMS_BranchNode`.

`subtype` - The subtype of the node. A number through 0-6, where 5 is string table.
 
`node_values` - The node parameters. Insert "any" if a value is variable. 

`labels` - Changes the QLabel text when a node is clicked.

`edits` - Change if the QLineEdits will be enabled or not when the node is clicked. 

# Loading
Open up FLW3 editor, and a menu called `Extensions` will be at the top of the application. It will be disabled until a `msbf` file is loaded.

Once a file is loaded, clicking the extensions will load it.

![image](https://github.com/AbdyyEee/FLW3-Editor/assets/82438230/2b21297c-6e31-4a7a-b4de-8add825b425f)

If a flowchart or node is selected, all of the nodes in the current list will be updated.

