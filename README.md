# Block Diagram & Signal Flow Graph Reduction Tool

A graphical user interface for creating and manipulating block diagrams and signal flow graphs, similar to MATLAB's Simulink interface.

## Features

- **Drag and Drop Interface**: Easily add blocks to the canvas by dragging from the toolbar
- **Block Types**:
  - Basic Blocks: Gain, Adder, Subtractor, Integrator, Differentiator
  - Signal Flow Graph: Nodes and Branches
  - Input/Output blocks
- **Connection System**: Connect blocks by clicking on connection points
- **Interactive Properties Panel**: Edit block properties (value, position)
- **Visual Feedback**: Selected blocks are highlighted, smooth connections with arrows
- **Modern UI**: Clean, MATLAB-like interface with gradient header and organized layout

## How to Use

1. **Open the Application**: Simply open `index.html` in a web browser

2. **Add Blocks**: 
   - Drag blocks from the left toolbar onto the canvas
   - Blocks can be positioned anywhere on the workspace

3. **Connect Blocks**:
   - Click on an output connection point (right side of a block)
   - Then click on an input connection point (left side of another block)
   - Connections are drawn automatically with arrows

4. **Edit Block Properties**:
   - Click on a block to select it
   - Use the properties panel on the right to:
     - Change block value
     - Adjust position
     - Delete the block

5. **Canvas Controls**:
   - **Clear Canvas**: Removes all blocks and connections
   - **Reduce Graph**: Placeholder for graph reduction algorithm
   - **Export**: Saves the canvas as a PNG image

## File Structure

```
BDRT FRONTEND/
├── index.html      # Main HTML structure
├── styles.css      # Styling and layout
├── script.js       # JavaScript functionality
└── README.md       # This file
```

## Technologies Used

- HTML5
- CSS3 (with modern features like flexbox, gradients)
- Vanilla JavaScript (no dependencies)

## Future Enhancements

- Implement graph reduction algorithms (Mason's gain formula, block diagram reduction)
- Add more block types (transfer functions, feedback loops)
- Save/load functionality
- Undo/redo operations
- Zoom and pan capabilities
- Signal flow graph specific features (forward paths, loops)

## Browser Compatibility

Works best on modern browsers:
- Chrome/Edge (recommended)
- Firefox
- Safari

## Notes

- The graph reduction feature is currently a placeholder and needs to be implemented with actual reduction algorithms
- The canvas uses HTML5 Canvas API for drawing connections
- All blocks are positioned absolutely for precise placement


