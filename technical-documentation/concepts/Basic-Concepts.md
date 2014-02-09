[HOME](Home) > [CONCEPTS](concepts) > **OVERVIEW**

Before diving deep into the system, it's best to become familiar with some basic concepts used throughout the documentation and by the framework.

### Subsystems
joola.io's development process is geared toward a community driven project, so we "broke" the framework into several components that work together.
Each subsystem is responsible for a different aspect of the framework and it's not a real cut-off project, rather than a logical/semantic distinction.

[Learn more about subsystems](subsystems)

### Collections
A collection is a data store where documents (the actual bits of data) are persisted into joola.io cache. Collections also contain metadata that
describe the stored data, for example, what dimensions and metrics the document contains.
Collection metadate is represented in JSON and includes all required details on the data stored and its attributes. By referencing this metadata, joola.io interprets
 queries into meaningful insights.

Data is introduced into the collection by [Beacon](the-beacon-subsystem) and later [queried](the-query-subsystem) and visualized.

[Learn more about collections](collections)

### Dimensions: Describe data
A dimension is an descriptive attribute or characteristic of an object that can be given different values.
For example, a geographic location could have dimensions called Latitude, Longitude, or City Name.
Values for the City Name dimension could be San Francisco, Berlin, or Singapore.
Browser, Device, Date are all examples of dimensions that may appear as part of joola.io.

Dimensions are system wide (based on the system/user permissions) and may appear in all of your reports,
though you might see different ones depending on the specific report.
Use them to help organize, segment, and analyze your data. In some reports, you can add and remove dimensions to see different aspects of your data.

[Learn more about dimensions](dimensions)

### Metrics: Measure data
Metrics are individual elements of a dimension that can be measured as a sum or a ratio.
For example, the dimension City can be associated with a metric like Population, which would have a sum value of all the residents of the specific city.
Visits, Page per Visit, and Average Visit Duration are examples of metrics that may be part of joola.io.

[Learn more about metrics](metrics)

#### Relationship between dimensions and metrics
Although dimensions and metrics can stand alone, they usually are used in conjunction with one another.
The values of dimensions and metrics and the relationships between those values is what creates meaning in your data.
For the greatest insights, dimensions are often associated with one or more metric.

In this example, the City dimension can be associated with the metrics Population and Area.
A ratio metric, like Population Density, could also be created with this data, giving even more insight about each of these cities:

|DIMENSION|METRIC|METRIC|
|---------|------|------|
|**City**|**Area (in sq. miles)**|**Population**|
|San Francisco|231|800,000|
|Berlin|334|3.5 million|
|Singapore|224|5.2 million|

