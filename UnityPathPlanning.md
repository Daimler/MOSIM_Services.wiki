# Unity Path Planning Service

## Overall Data


| Property             |  Values |
| --- | ------ |
| Name                 |PathPlanningService |
| Nature               | - |
| Programming Language | C#, Unity |
| Development Tools    | Unity, Visual Studio 2017 |
| Additional Libraries | - |
| Databases            | - |
| License              | MIT  |



## Functionalities

Within the following an overview of the UnityPathPlanningService is provided.
The path planning service generally allows to plan a path using a specific start and end location. Moreover, the scene that should be considered for the planning must be explictely specified. Therewith, it is also possible to use a subset of the available scene which might be required for collision handling and path planning.


## Interface
The path planning service currently has a single method for accessing its functionality. The thrift interface is presented below:

### Compute Path (global planning)
`MPathConstraint ComputePath(MVector start, MVector goal, List<MSceneObject> sceneObjects, map<string, string> properties)`

The service furthermore requires parameters which must be set using the properties.
The parameters are illustrated below in detail:

| Name | Type | Required| Description|
| ------ | ------ | ----- |----- |
| mode | {"2D","3D"}| yes | Specifies the operation mode, whether 2D or 3D paths should be planned.|
| pathPlanningID| ID| no |ID which is linked to the transmitted scene for the path planning.|
| reuseEnvironment| bool| no |Specifies if the identical environment should be reused.|


If a 2D path is planned the MVector must be set up with the x-z coordinate of the plane (e.g. new MVector(x,z)).
For a 3D path, three dimensions must be specified within the MVector (e.g. new MVector(x,y,z)).

The function generally returns a list of type MVector.
Depending on the selected mode, each MVector contains 2 or 3 dimensions. This must be explictely considered by the service consumer.
Additionaly, the service also allows to reuse already transmitted scenes. For this purpose the pathPlanningId in conjunction with the reuseEnvironment is utilized.



If a path has been planned in before with a specific path planning ID and the service is executed a second time using the same ID and reuseEnvironment set to true, the service utilizes the stored environment. This means that the transfer of the scene data is obsolete. Consequently, the consumer does not need to provide the list of MSceneObjects for transfer.
All in all, this improves and saves performance.

![image](uploads/5902582d4c12c48860ad89983eca8b7d/image.png)

## Examples

Within the following examples for utilization of the provided service are illustrated.

### Computation of 2D path

The following example schematically illustrates the utilization of the service to compute a 2D path.

#### C#

```cs
//First get the desired start position from the scene
MVector3 startPositionVec3 = this.SceneAccess.GetTransformByID("startID").Position;

//Get the desired goal position from the scene
MVector3 goalPositionVec3 = this.SceneAccess.GetTransformByID("goalID").Position;

//Convert the start/goal position to MVector which represents arbitrary dimensions
//This is a simplified illustration in here.
MVector startPosition = new MVector(startPositionVec3.X,startPositionVec3.Z);
MVector goalPosition= new MVector(goalPositionVec3.X,goalPositionVec3.Z);


//Get all object of the scene
List<MSceneObject> sceneObjects = SceneAccess.GetSceneObjects();

//Define the parameters for the service
Dictionary<string,string> parameters = new Dictionary<string,string>();
parameters.Add("mode","2D");
//Optionally use the pathplanningId and reuse environment
parameters.Add("pathPlanningID","xyz");
parameters.Add("reuseEnvironment",true.ToString());


//Compute the path using the pathPlanning Service
//The MVector of the results now contains 2 values each
MPathConstraint results =  Service.Access.PathPlanningService.ComputePath(startPosition,goalPosition, sceneObjects, parameters)

```




### Computation of 3D path

The following example schematically illustrates the utilization of the service to compute a 3D path.

#### C#

```cs
//First get the desired start position from the scene
MVector3 startPositionVec3 = this.SceneAccess.GetTransformByID("startID").Position;

//Get the desired goal position from the scene
MVector3 goalPositionVec3 = this.SceneAccess.GetTransformByID("goalID").Position;

//Convert the start/goal position to MVector which represents arbitrary dimensions
//This is a simplified illustration in here.
MVector startPosition = new MVector(startPositionVec3.X,startPositionVec3.Y,startPositionVec3.Z);
MVector goalPosition= new MVector(goalPositionVec3.X,goalPositionVec3.Y,goalPositionVec3.Z);


//Get all object of the scene
List<MSceneObject> sceneObjects = SceneAccess.GetSceneObjects();

//Define the parameters for the service
Dictionary<string,string> parameters = new Dictionary<string,string>();
parameters.Add("mode","3D");

//Compute the path using the pathPlanning Service 
//The MVector of the results now contains 3 values each
MPathConstraint results =  Service.Access.PathPlanningService.ComputePath(startPosition,goalPosition, sceneObjects, parameters)

```


## Known Issues







## Technical Information


## Licensing


