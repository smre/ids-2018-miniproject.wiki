- Clean data
  - Parse XML
  - Identify and remove useless data
  - Throw the XML away, instead get the data from osmnx and save it to disk

- Read about OpenStreetMap file format
  - Obsolete, instead study the osmnx-dataframes
  - We need to know if a map point is on a street or in a building etc. Preferably get all the street points/polygons/whatever inside a bounding polygon
  - Buildings are easier to get, there's a method for it in osmnx

- Services in Helsinki
  - Find out how to get the data & download all of it

- Traffic sign & parking spot data
  - We need to know if a map point is near a sign & which sign
  - We also need to know, if a map point is in a free/paid parking zone

- Features for prediction
  - Start adding feature candidates to the wiki page

- Find out how to gather all feature information for a single map point

- Construct training data

- Fit model

- Apply model for each point in street graph

- Attach predicted risk into street graph points

- Visualize results