# A Guide to GodPlot
## Node descriptions
### Graphs
In GodPlot graphs are Control nodes that can be used with the same understanding of layout, sizing, and themes used for regular control nodes.
![image](https://github.com/user-attachments/assets/7abc3b34-42cd-4423-806b-394c3fcc54ea)\
\
The two available graph nodes are:
* **Graph2D**: used for scatter plots, line graphs, area graphs, or any combination of the three.
* **Histogram**: used for histograms (multiple series supported).
\

### Series
A series is a data-storage object that can hold one collection of data. A series must be added to an appropriate graph for the data to be represented visually. 
![image](https://github.com/user-attachments/assets/c6be0bc1-c91c-40e0-a7b5-80e64e02c27f)\
All Series2D nodes work with the Graph2D while the HistogramSeries only works with a Histogram.
***
## Graph2D
### 1. Instantiating a Graph2D
A Graph2D node can be added in the scene tree:\
![image](https://github.com/user-attachments/assets/2ac150ab-a1ec-4c40-a868-878d58dc823b)\
or through a script:
```GDScript
var graph_2d = Graph2D.new()
add_child(graph_2d)
```
### 2. Attaching a Series2D to the graph
To attach a **Series2D** (ScatterSeries, LineSeries, or AreaSeries) node to this graph, you can either add the node as a child in the scene tree (as shown in the above image) or create the series in script and use the `add_series()` method available for all graphs:
```GDScript
area_series = AreaSeries.new(Color(0, 0, 1, 0.5))
graph_2d.add_series(area_series)
```
*Note that only a **Series2D** series will be recognized by a Graph2D node.

### 3. Adding data to the Series2D
All Series2D nodes can receive data through the editor or through script.\
**Editor**: data can be manually entered in the inspector as shown here:\
![image](https://github.com/user-attachments/assets/6ad87353-3aa3-445b-b511-9f841a5ade18) \
**Script**: data can be added to a series_2d using the following methods
```GDScript
area_series.add_point(5, 10.0)
line_series.add_point_vector(Vector2.ONE * 50)
```
If a large collection of data needs to be added at once, `set_data()` or `set_data_from_Vector2_array()` can be used.
```GDScript
var vector2_array : Array[Vector2] = [Vector2.UP, Vector2.DOWN, Vector2.LEFT, Vector2.RIGHT]
area_series.set_data(PackedVector2Array(vector2_array))
line_series.set_data_from_Vector2_array(vector2_array)
```
***
## Histogram
### 1. Instantiating a Histogram
A Histogram node can be added in the scene tree:\
![image](https://github.com/user-attachments/assets/17d37488-f73b-45ca-83e3-27cccd04dd1e)\
or through a script:
```GDScript
var histogram = Histogram.new()
add_child(histogram)
```
### 2. Attaching a HistogramSeries to the graph
To attach a **HistogramSeries** node to this graph, you can either add the node as a child in the scene tree (as shown in the above image) or create the series in script and use the `add_series()` method available for all graphs:
```GDScript
hist_series = HistogramSeries.new(Color(0, 0, 1, 0.5))
histogram.add_series(hist_series)
```
*Note that only a **HistogramSeries** series will be recognized by a Histogram node.

### 3. Adding data to the HistogramSeries
All HistogramSeries nodes can receive data through the editor or through script.\
**Editor**: data can be manually entered in the inspector as shown here:\
![image](https://github.com/user-attachments/assets/57fe8389-f8ff-4745-bf52-31e27c628b7a) \
**Script**: data can be added to a HistogramSeries using the following methods
```GDScript
var data_array : Array[float] = [1, 1, 2.0, 3, 5]
hist_series.add_point(10.0)
hist_series.add_array(data_array)
hist_series.set_data(data_array)
```