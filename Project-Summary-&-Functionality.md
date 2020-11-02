Using star data from a friend. physicist who studies core collapse supernova from the end stages of a star's life to its explosion, to map it along in a 3D outer-space plane. The star will be rendered using x, y coordinates for position data (km) and  the 3D aspect (z-axis) calculated by geometry. The star data is collected in a grid form with  ~25000 snapshots of the stars’  “cells” taken per millisecond. There are 4000 milliseconds worth of data for a total of 4 minutes of time though I will use a reasonable time-step to render changes in the star.

Will visualize temperature data using some type of heat mapping on the rendered cells. The star is interactive (rotates) and the user can zoom in and out. The user has the choice to observe entropy data as well. As entropy changes over the course of 4 minutes the star will eventually explode. Depending on progress, will add audio to augment user experience. 

Technologies, Libraries, APIs (tentative)
- HDF5 file extraction to JSON format. TensorFlow.js possibly, still looking.
- For 3D rendering and manipulation: seenjs, scenejs, or cannon.js. Canvas has rotate abilities also.