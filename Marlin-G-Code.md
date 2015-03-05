[G0/G1](#g0g1-move): Move

Move the specified axes to new coordinates at an optional speed, limited to the max speed of the machine. Coordinates may be Absolute or Relative depending on the positioning mode ([G90](#g90-set-to-absolute-positioning) / [G91](#g91-set-to-relative-positioning)). Absolute positioning is the default for RepRap machines.

### G0/G1: Move
    Usage: G0 Xnnn Ynnn Znnn Ennn Fnnn Snnn
           G1 Xnnn Ynnn Znnn Ennn Fnnn Snnn

    X = Destination X position
    Y = Destination Y position
    Z = Destination Z position
    E = Destination E position
    F = Feedrate in mm/min
    S = Endstop check. 1=yes 0=no

