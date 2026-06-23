Zigzag Algorithm Converter
This project is a standalone, interactive tool that runs a classic text-scrambling algorithm known as the Zigzag Conversion. It is built onto a single web interface using standard HTML for layout, a terminal-style design via CSS, and pure JavaScript logic.
Core Purpose
The application takes any single word or sentence provided by a user and visualizes it as a grid that moves up and down like a wave across a custom number of rows. Once the text is split into these zigzag lines, the system reads the letters horizontally from the top line straight through to the bottom line to generate a completely new, mathematically scrambled word.
Key Features
Custom Rows Matrix: Users can dynamically change the number of rows to see how it modifies the shape of the wave and changes the final calculated output.
Smart Word Boundaries: Handles edge cases seamlessly. If a user chooses only one row, or enters a word that is too short to be staggered, the program recognizes this instantly and returns the word safely without breaking.
Live Execution Console: Features a dark, high-contrast user interface that mimics a real programmer's terminal, showing your input, the configurations chosen, and the final output side-by-side.
How to Test the Pre-loaded Example
The application comes pre-loaded with standard parameters to demonstrate the algorithm instantly on page load:
Input String: "PAYPALISHIRING"
Number of Rows: 3
The Wave Pattern Created in Memory:
Line 1: P . . . A . . . H . . . N
Line 2: . A . P . L . S . I . I . G
Line 3: . . Y . . . I . . . R . . .
Calculated Final Result: "PAHNAPLSIIGYIR"
Technical Architecture
Visual Interface: Created inside a single, lightweight HTML and CSS frame designed to look clean and legible on any smartphone screen size.
Traditional Programming Logic: Written strictly using standard JavaScript function declarations (no arrow syntax) to maintain high backward compatibility and clear logic paths.
