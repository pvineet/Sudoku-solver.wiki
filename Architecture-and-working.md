# Architecture
The hardware will have a SIMD(single instruction multiple data) architecture, which means a small basic unit will be repeated to the complete architecture. There will be a state machine will provide instructions to the cells.

# Working
## Initialization
Initialization will involve loading the Puzzle into the cells. The empty cells will be initialized with value 0.

## Communication
Depending on the instruction the cells can communicate with other cells in a row/column/sub-block.
