# Welcome to the GraVE + Compiler planning
## Graphical Editor 
### Absolutely necessary functionality

  * check for project change -> close/save warnings (hashCode?) +
  * cut/copy/paste of nodes and subgraphs
    * `addNewEdge`: Add single edge (from panel) (selected after insertion)
    * `removeEdge`: Remove single edge (selected)
    * `addNewNode`: Add single node (from panel) (selected ...)
    * `removeNodes`: Remove selected node(s) (with connected edges to the outside)
    * `copyNodesNew`: Copy selected node(s) (to "clipboard" (keep id's?))
    * `cutNodesNew`: Cut selected node(s) (Copy and Remove (s.a.))
    * `pasteNodesNew`: Add node(s) in the clipboard

      (eventually create unique id's, copy on paste?)
      
      can be merged with "Add new node": leave id null to signal new node

  * integrate the automaton compiler (at least start compilation from GUI)
  * undo/redo for all editing
    * new node, new edge, remove, cut, paste (see above)
    * name, text, position, control point, docking point
    * Some are combinations of others, e.g., move node will also change edges
    * ChangeNodeAction, ChangeEdgeAction:
      store state before change to be able to reset
### Nice to have
    * Edge/MyDocumentListener: what about a component with border around
      the RSyntaxTextArea instead?
    * working zoom
    * proper edge routing
    * more efficient grid manager based on QuadTree
    * split code editor to see two code snippets at the same time
    * have all font/color/style settings in a way that makes "skinning" possible
    * node context menu: add start (valid) edge
    * use VOnDA grammar to check code snippets for syntax problems
## Robodemo 
   * Convert code snippets to VOnDA (hallucinating)
   * put it through the compiler to get an impression of the code produced
## Compiler
### Absolutely necessary functionality
   * Use the produced Robodemo code to think about improvements
   * Modify code generation, if necessary
### Nice to have
   * Use freemarker for code generation

