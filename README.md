# Verilator VGA Simulator for Tiny Tapeout

You might use this code because you want better performance than
[vga-playground](https://vga-playground.com/) or some specific I/O
customization to go along with your design.

Clone this repo in the root directory of your Tiny Tapeout VGA project, change
to the directory, build and run it:

```
git clone https://github.com/jar/vga_sim
cd vga_sim
make sim
```

This reads the info.yaml file and uses Verilator to compile the code under the
root `src`. Most projects presently use the 640x480 timings used by VGA
playground, which is the default. Other timings are supported. You can see a
list of runtime options, including other VGA modes, with `--help`. You can
record a GIF with `make gif`
