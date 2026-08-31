# testVerticalAlignment

This routine is a minimal diagnostic for the vertical flat-alignment workflow. It connects to the Suruga-Seiki system, records the analog voltage reported by the alignment interface before the search, performs a flat alignment of the left arm on X1/Z1, and records the voltage again after the alignment completes.

It is useful for confirming that the alignment process can access the OPM analog output and for observing whether the measured analog voltage changes after an alignment. Unlike a multi-waveguide measurement routine, it performs one alignment only and does not create an output file.