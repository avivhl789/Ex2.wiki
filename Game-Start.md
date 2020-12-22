# How does the game begin?
***
Once we got the Json string from the server, we use the `loadFromJson()` function in order to take apart the Json file into the components needed in order to reconstruct the graph with all the nodes and edges it contains and initiate the algorithm that will run on the graph using the `init(gragh)` function.

**initiating the algorithm with the reconstructed graph:**
```java
@Override
    public void init(directed_weighted_graph g) {
        this.gr = g;
    }
```

**loading info from Json:**
```java
 public boolean loadFromString(String js) {
        try {
            JSONObject holder = new JSONObject();
            JSONTokener buff = new JSONTokener(js);
            holder.put("Graph", buff.nextValue());
            JSONObject json_object = (JSONObject) holder.get("Graph");

            JSONArray EdgesList = (JSONArray) json_object.get("Edges");
            JSONArray NodesList = (JSONArray) json_object.get("Nodes");

            DWGraph_DS temp = new DWGraph_DS();

            for (int i = 0; i < NodesList.length(); i++) {
                int key = NodesList.getJSONObject(i).getInt("id");
                node_data N = new nodedata(key);
                geo_location p = new geolocation(NodesList.getJSONObject(i).getString("pos"));
                N.setLocation(p);
                temp.addNode(N);
            }
            for (int i = 0; i < EdgesList.length(); i++) {
                int src = EdgesList.getJSONObject(i).getInt("src");
                int dest = EdgesList.getJSONObject(i).getInt("dest");
                double w = EdgesList.getJSONObject(i).getDouble("w");
                temp.connect(src, dest, w);
            }
            init(temp);
            return true;
        } catch (Exception e) {
            e.printStackTrace();
            return false;
        }
    }
```

We use a double nested hashmap in order to store the shortest path for each node in the form of <starting node, <ending node, PathHelper>.
The PathHelper is a class that contains:
* A list of all the nodes that constitute the shortest path.
* The total cost of traversing said path.
* The Pokémon to whom the path leads.

During the initiation of the game, the starting places of the agents are assigned as so each agent starts next to each Pokémon using the `AgentsSetStartPlace(game_service game)` function.

Once we finish reconstruction the graph and starting up the algorithm with said graph, we run Dijkstra's algorithm from every node to every node in order to map out the entire graph, which is then stored in the double nested hashmap.

Once we mapped out the entire graph, only then do we actually start running the game.