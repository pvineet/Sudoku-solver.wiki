The cell module to be implemented in verilog

# Signals
## Inputs
1. clk
2. rst
3. way to read in initial values
4. way to read in possible values from controller[for unsolved blocks]
5. Op code/instruction
6. handshake signals for op code


## Outputs
1. is_solved
2. way to provide solved value of the cell
3. op code Handshake signals out
4. is_solved


## Registers
1. x location (Should this be hard-coded)
2. y location (Should this be hard-coded)
3. cell value (0 if unsolved)

