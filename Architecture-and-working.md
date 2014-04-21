# Architecture
The hardware will have a SIMD(single instruction multiple data) architecture, which means a small basic unit will be repeated to the complete architecture. There will be a state machine will provide instructions to the cells.
Will there be a watchdog timer?(exit condition for unsolvable puzzles)

# Modules
1. Cell
2. Controller
3. Mux from controller to cells
4. Mux from cells to controller

we could have a mux connected to each cell which takes care of routing the data in row/col/sub-blk evaluate stage

# Working
## Initialization
Initialization will involve loading the Puzzle into the cells. The empty cells will be initialized with value 0.

## Communication
Depending on the instruction the cells can communicate with other cells in a row/column/sub-block.

## Steps/Instruction to cells
* Load initial values
* Collect known values in a row/column/sub-block
* Provide the collected data from the previous step to the empty cells
* Empty cells eliminate numbers from their array of possible values
* If number of possible values == 1; change state and assign the value

## State Machine/Controller
The function of the state machine will be
* Keep track of solved or unsolved rows/columns/sub-blocks

### Steps
1. Solve row; Track solved/unsolved rows
2. Solve columns; Track solved/unsolved columns
3. Solve Sub-blocks Track solved/unsolved sub-blocks

