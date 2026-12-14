# Manufacturing notes

The Gerber and Excellon files in `../manufacturing/Gerber_Final/` were generated from the supplied KiCad 10.0.8 PCB project and loaded together in KiCad Gerber Viewer during the design session.

Before fabrication:

1. Re-open the saved PCB and regenerate the plots from the exact final revision.
2. Confirm the closed Edge.Cuts profile and the intended board dimensions (48 mm × 16.5 mm).
3. Confirm the board-house copper stack-up and layer count.
4. Verify PTH and NPTH drill classification, hole sizes and plating requirements.
5. Check track widths, clearances, annular rings, mask openings and silkscreen-to-pad spacing against the selected fabricator's rules.
6. Verify all component lead diameters, pitches, connector body dimensions and LED polarity against manufacturer datasheets.
7. Obtain a DFM review from the selected board house.

These notes record the CAD export workflow; they are not fabrication approval. The board has not yet been manufactured or electrically tested.
