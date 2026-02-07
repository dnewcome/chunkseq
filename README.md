# ChunkSeq

A modular MIDI sequencer prototype that breaks away from traditional grid-based clip automation. ChunkSeq models musical sequences as reactive "chunks" in a node graph, allowing for dynamic, event-driven composition.

![ChunkSeq Interface](https://img.shields.io/badge/status-prototype-orange)

## Overview

ChunkSeq reimagines music sequencing by treating MIDI patterns as independent, composable units (chunks) that respond to trigger events and can be manipulated in real-time. Rather than being locked to a timeline, chunks exist in a graph where they can be triggered, looped, and transformed dynamically.

## Features

### Node-Based Sequencing
- **Visual Node Graph**: Drag and position chunks on an infinite canvas
- **Multiple Chunks**: Create as many independent sequence chunks as needed
- **Real-time Selection**: Click any node to edit its MIDI content in the piano roll below

### Chunk Inputs
Each chunk node has the following controllable inputs:

- **Trigger**: Start/stop playback of the chunk
- **Loop Start**: Set the starting point of the loop (in beats)
- **Loop End**: Set the ending point of the loop (in beats)
- **Transpose**: Shift all notes up or down by semitones (-24 to +24)

### Chunk Outputs
- **Loop End Output**: Pulses every time the chunk completes a loop cycle
  - Visual feedback with glowing indicator
  - Can be used for triggering other chunks (future feature)

### Piano Roll Editor
- **Click to Add**: Click anywhere on the grid to add a note
- **Click to Delete**: Click existing notes to remove them
- **Resize Notes**: Drag the right edge of notes to adjust duration
- **Grid Snapping**: Automatic 1/16th note quantization
- **Visual Feedback**: Color-coded notes with velocity indication
- **Piano Keys**: Note names displayed on the left side

### Transport Controls
- **Play/Pause**: Start and pause global playback
- **Stop**: Stop all chunks and reset playheads
- **BPM Control**: Adjust tempo from 40-240 BPM
- **Status Display**: Real-time feedback on actions

### Visual Feedback
- **Playhead Progress**: Each node shows a progress bar indicating loop position
- **Active State Indicators**: Input/output ports glow when active
- **Selected State**: Highlighted border on selected nodes
- **Loop End Pulse**: Visual pulse animation when loop completes

## Getting Started

### Requirements
- Modern web browser with Web Audio API support (Chrome, Firefox, Safari, Edge)
- No build tools or server required

### Running the Prototype
1. Open `midi-sequencer.html` in your web browser
2. Click the "+ Add Chunk" button to create new sequence nodes
3. Click a chunk node to select it and edit in the piano roll
4. Add notes by clicking in the piano roll grid
5. Click the "Trigger" button on a chunk to enable playback
6. Press "Play" to start the transport

### Basic Workflow
1. **Create** a chunk using the "+ Add Chunk" button
2. **Select** the chunk by clicking on it
3. **Edit** notes in the piano roll at the bottom
4. **Trigger** the chunk to enable playback
5. **Play** the transport to hear your sequence
6. **Adjust** loop points, transpose, or add more chunks as needed

## Controls Reference

### Node Graph
- **Click Node**: Select for editing in piano roll
- **Drag Node**: Reposition in the graph
- **Trigger Button**: Enable/disable chunk playback

### Piano Roll
- **Left Click**: Add note at grid position
- **Click Note**: Delete note
- **Drag Note Edge**: Resize note duration
- **Clear All Notes**: Remove all notes from selected chunk

### Keyboard Shortcuts
Currently none implemented (future enhancement)

## Technical Details

### Built With
- **Vanilla JavaScript**: No frameworks, pure ES6+
- **Tone.js**: Web Audio synthesis and scheduling
- **HTML5 Canvas**: Piano roll rendering
- **CSS3**: Modern styling and animations

### Architecture
- **Chunk Class**: Encapsulates MIDI data, playback state, and visual representation
- **Event-Driven**: Chunks respond to trigger inputs and fire output events
- **Real-time Audio**: Uses Tone.js Transport for sample-accurate MIDI playback
- **Immediate Mode Rendering**: Piano roll redraws on every interaction

### Audio Configuration
- **Synthesis**: Polyphonic synthesizer with triangle oscillator
- **Timing**: Tone.js Transport with precise scheduling
- **Loop Implementation**: Tone.Sequence with configurable loop points
- **MIDI Range**: C1 (24) to C7 (96)

## Roadmap / Future Features

### Core Functionality
- [ ] Save/load projects to JSON
- [ ] Undo/redo system
- [ ] Copy/paste chunks
- [ ] Multi-select and bulk operations
- [ ] Keyboard shortcuts

### Advanced Sequencing
- [ ] Connect chunk outputs to other chunk inputs
- [ ] Visual connection cables between nodes
- [ ] Probability gates for triggering
- [ ] Conditional logic nodes
- [ ] Tag-based scene triggering
- [ ] Multiple playback heads per chunk

### MIDI & Audio
- [ ] MIDI file import/export
- [ ] External MIDI device support
- [ ] Multiple instrument tracks
- [ ] Audio sample playback
- [ ] VST/plugin support (via JUCE port)

### UI/UX Enhancements
- [ ] Zoom and pan in node graph
- [ ] Minimap for navigation
- [ ] Dark/light theme toggle
- [ ] Customizable grid snapping
- [ ] Velocity editor in piano roll
- [ ] Note selection and multi-edit

### JUCE Desktop App
- [ ] Port to C++ with JUCE framework
- [ ] Native plugin hosting
- [ ] Better performance for large projects
- [ ] Full MIDI I/O support
- [ ] Audio recording and export

## Design Philosophy

ChunkSeq is built on the principle that music sequencing should be **modular**, **reactive**, and **explorative**:

- **Modular**: Each chunk is an independent unit with clear inputs and outputs
- **Reactive**: Chunks respond to events rather than timeline positions
- **Explorative**: Easy to experiment with different arrangements and transformations
- **Non-destructive**: Original patterns remain intact when transposed or looped differently

This approach enables composition through **systems thinking** rather than linear arrangement, making it particularly suited for:
- Live performance and improvisation
- Generative and algorithmic music
- Non-linear song structures
- Rapid prototyping of musical ideas

## Known Limitations

- No persistent storage (refresh loses all work)
- Single instrument/synth for all chunks
- No MIDI export yet
- Limited undo capabilities
- Piano roll doesn't support note dragging
- No audio recording/export

## Contributing

This is currently a prototype/proof-of-concept. Feedback and ideas welcome!

### Development Setup
No build process required. Simply edit `midi-sequencer.html` and refresh your browser.

### Testing
Open the HTML file and test directly in the browser. Check console for any errors.

## License

[Choose appropriate license - MIT, Apache 2.0, etc.]

## Acknowledgments

- **Tone.js** - Web Audio framework for synthesis and scheduling
- Inspired by modular synthesis workflows and node-based composition tools

## Contact

[Your contact information or project repository link]

---

**Note**: This is a web-based prototype. A native JUCE application is planned for production use with enhanced performance and full MIDI/plugin support.