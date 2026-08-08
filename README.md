# Verilog N:1 Multiplexer Generator

A small Python script that generates Verilog code for an N-to-1 multiplexer of a configurable data width. You answer a few prompts and it writes a ready-to-open `.v` file to the current directory.

## Features

- Generates an N-to-1 mux for any power-of-two number of inputs
- Configurable data width (1 bit or wider buses)
- Automatically derives the select-line width from the number of inputs
- Behavioral (`case`-based) style output
- Saves the result to a `.v` file and prints it to the console

## Requirements

- Python 3 (uses only the standard library)

## Usage

```bash
python mux_verilog_generator.py
```

You will be prompted for:

| Prompt | Meaning | Example |
|--------|---------|---------|
| Number of inputs | How many data inputs the mux has (power of two) | `4` |
| Data width | Bit width of each input/output | `8` |
| Module name | Verilog module name (press Enter for the default) | `mux_4to1` |
| Filename | Output file name (press Enter for `<module>.v`) | `mux_4to1.v` |

The generated Verilog is printed to the screen and saved to the chosen file.

## Example

Running with 4 inputs and a data width of 8 produces a module named `mux_4to1` with inputs `in0`-`in3`, a 2-bit `sel` line, and an 8-bit `out`.
