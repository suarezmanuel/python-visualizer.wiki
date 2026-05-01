## What is the necessity for this project? What problems does it solve?
To understand a project, a developer needs to read the source code over and over and make notes to himself to make a mental map, the idea is to make that map for him from file imports. And tools to make code surfing easier, to solve the following questions;
where does this function originate? what definitions does this function use, are they still relevant? where is this module used, is it relevant?

## What are the main features
- which definitions, modules does a function use?
- where do imports of a module originate?
- mark a definition as obsolete, who is still using it? 

## What tools are needed, to be learnt or to be made
- I need a tool to check where is the imported function's definition
- I need a graphing tool to draw the module-graph
- I need a tool to check where a definition is being used
- I need a tool to check circular imports
- I need a tool to plot circular imports in the module graph

## Which programming language/s
- python, I want to leverage either the python interpreter or a static code analyzer

## Which technical decisions

### code analyzing
- I do not want to run arbitrary code, all analyzing must be static

### graphing modules
- the graph is directed
- libraries should not have outgoing edges, they shouldnt be recursed into
- receive node names to not analyze, like `typing` library, it doesn't tell much about a module
- disconnected sub-graphs need to be separated and colored differently, with an outline or a grouping
- disconnected sub-graphs of similar qualities need to be organized, each given an index. Maybe based on sum of degrees
- merge sub-graphs that are very similar, make it so all modules with only one node are merged into one sub-graph
