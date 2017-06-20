# Auto-Analysis Files
The processed auto-analysis files contain derived information from individual particle images as well as time and location information of the particles in the decompressed image files. 

## Variables
All variables are stored as doubles.

| Name | Dimension(s) | Description |
| --- | --- | --- |
| Time_in_seconds | time | Arrival time of particles’ leading edge |
| position | time, pos_count | Particle position |
| image_length | time | Max length of particle in the direction perpendicular to the diode array |
| image_width | time | Max length of particle in the direction parallel to the diode array |
| image_area | time | Area of particle based on the number of diodes shaded |
| image_touching_edge | time | Flagged if end diodes are shadowed | 
| image_auto_reject | time | Particle reject status, based on thresholds imposed on aspect ratio, percent shadowed area, and whether an image is hollow, split, or has zero area |
| image_hollow | time | Flagged if image is hollow |
| image_center_in | time | Flagged if center of particle is in bounds |
| image_axis_ratio | time | Max vert. length in pixels / max horiz. length in pixels |
| image_diam_circle_fit | time | Diameter assuming circular when particle is toughing edge of diode array (following Heymsfield & Parrish 1978) |
| image_diam_horiz_chord | time | Maximum horizontal length in pixels |
| image_diam_vert_chord | time | Maximum vertical length in pixels |
| image_diam_minR | time | Diameter of smallest enclosing circle |
| image_diam_AreaR | time | Area equivalent diameter assuming circular particle |
| image_perimeter | time | Particle image perimeter based on number of border pixels |
| percent_shadow_area | time | Total area / (length x width) X 100 |
| max_hole_diameter | time | Diameter of hole within a hollow particle based on the maximum number of ‘empty’ pixels |
| holroyd_habit | time | Habit category based on x-length, y-length, area, angle, and perimeter change (following Holroyd 1987) |
| area_hole_ratio | time | Area / max hole diameter |
| inter_arrival | time | Inter-arrival time between particles |
