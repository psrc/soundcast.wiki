http://twiki.psrc.local/Data/CreateOSMAll-StreetsNetwork

aysim uses a fine-grained "all-streets" network to calculate accessibility for activity modeling. This network is different than the model network and includes all local streets and small arterials, which are generally not used in the travel model due to size limitations in assignment. The all-streets network is also used to build a separate Daysim input, the node-to-node parcel distance file. This node-to-node file is built from the all-streets network.
The process below describes the process of downloading and formatting the all-streets Open Street Maps (OSM) network, then building a node-to-node-distance input from that OSM network. The final results of this process will produce the following files:
node_index_2014.txt
node_to_node_distance_2014.h5
parcel_nodes_2014.txt
1. Download OSM data and build a shapefile:
Go to https://www.openstreetmap.org/export#map=10/47.6534/-121.9812
Click on Export which will open up a panel where you can enter a bounding box.
The coordinates for our region are: (46.73, -123.03, 48.3, -120.95)
Download the data using the overpass API
Use this arcgis editing tool to import the OSM data as a shapefile: https://www.arcgis.com/home/item.html?id=75716d933f1c40a784243198e0dc11a1

2. Create a Network from the OSM data:
Use select by attributes to select the “types” you are interested in keeping. For 2014, I used the following query:
> highway = 'trunk' OR highway = 'trunk_link' OR highway = 'motorway' OR highway = 'motorway_link' OR highway = 'primary' OR highway = 'primary_link' OR highway = 'residential' OR highway = 'road' OR highway = 'secondary' OR highway = 'service' OR highway = 'tertiary' OR highway = 'tertiary_link' OR highway = 'secondary_link' OR highway = 'cycleway' OR highway = 'footway' OR highway = 'pedestrian' OR highway = 'living_street' OR highway = 'unclassified' OR highway = 'steps'