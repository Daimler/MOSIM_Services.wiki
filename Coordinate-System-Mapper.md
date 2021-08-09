# Coordinate System Mapper

## Overall Data
| Property             |  Values |
| --- | ------ |
| Name                 | Coordinate System Mapper |
| Nature               | Maps transformations from and to the MMI framework coordinate system.  |
| Programming Language | C# |
| Development Tools    | Visual Studio 2019 |
| Additional Libraries |  |
| Databases            | - |
| License              | MIT |

## Functionalities

The coordinate system mapper is assisting developers integrating their own target engines, MMUs and services, by transforming MTransforms, MQuaternions and MVector3 to the MMI coordinate system and back. 

### Interface

```javascript
enum MDirection { Right, Left, Up, Down, Forward, Backward}

service MCoordinateSystemMapper extends MMIServiceBase
{
   math.MTransform TransformToMMI_L(1: math.MTransform transform, 2: list<MDirection> coordinateSystem),
   math.MTransform TransformToMMI(1: math.MTransform transform, 2: MDirection firstAxis, 3: MDirection secondAxis, 4: MDirection thirdAxis),
   math.MTransform TransformFromMMI_L(1: math.MTransform transform, 2: list<MDirection> coordinateSystem),
   math.MTransform TransformFromMMI(1: math.MTransform transform, 2: MDirection firstAxis, 3: MDirection secondAxis, 4: MDirection thirdAxis),

   math.MQuaternion QuaternionToMMI_L(1: math.MQuaternion quat, 2: list<MDirection> coordinateSystem),
   math.MQuaternion QuaternionToMMI(1: math.MQuaternion quat, 2: MDirection firstAxis, 3: MDirection secondAxis, 4: MDirection thirdAxis),
   math.MQuaternion QuaternionFromMMI_L(1: math.MQuaternion quat, 2: list<MDirection> coordinateSystem),
   math.MQuaternion QuaternionFromMMI(1: math.MQuaternion quat, 2: MDirection firstAxis, 3: MDirection secondAxis, 4: MDirection thirdAxis),
   
   math.MVector3 VectorToMMI_L(1: math.MVector3 quat, 2: list<MDirection> coordinateSystem),
   math.MVector3 VectorToMMI(1: math.MVector3 quat, 2: MDirection firstAxis, 3: MDirection secondAxis, 4: MDirection thirdAxis),
   math.MVector3 VectorFromMMI_L(1: math.MVector3 quat, 2: list<MDirection> coordinateSystem),
   math.MVector3 VectorFromMMI(1: math.MVector3 quat, 2: MDirection firstAxis, 3: MDirection secondAxis, 4: MDirection thirdAxis),  
 
}

```

The service offers several interfaces to map MTransform as well as MVector3 and MQuaternion separately. The target coordinate system can be either provided as three individual axis definitions (firstAxis, secondAxis, thirdAxis) or a list of MDirections with [firstAxis, secondAxis, thirdAxis] order. For each possibility, there is a *toMMI and a *fromMMI converting either a transformation from the defined coordinate system to the MMI coordinate system or to transform from the MMI coordinate system to the defined coordinate system. 

The axes are defined in a screen-space fashion. Up points to the world sky, Down to the ground, Forward along the camera direction, Backward in opposite direction. 
The MMI internal coordinate system is defined as (Right, Up, Forward), as the x-axis defines movements to the right, the y-axis movement in sky direction and the z-direction in the camera forward direction. As a result of the axis definitions, the coordinate system handedness (in this case left-handed) can be derived. 

### Examples

Unreal Engine has a left-handed coordinate system with z as the up axis, x as the forward axis and y as the right axis. Hence, all transform functions have to be initiated with (MDirection.Forward, MDirection.Right, MDirection.Up). As a result, an MQuaternion q will be transformed to the MMI coordinate system as a new MQuaternion(q.y, q.z, q.x, q.w) and a MVector v will be transformed as a new MVector3(v.y, v.z, v.x). 
The service could be used as: 

```csharp
MTransform tUnreal = ...; // Transformation with Unreal Engine coordinate system
MTransform tMMI; // Same transform, but in MMI coordinate system. 
tMMI = service.TransformToMMI(tUnreal, MDirection.Forward, MDirection.Right, MDirection.Up);
```

Blender utilizes a right-handed coordinate system with z as the up axis, x as the right axis and y as the forward axis. Hence, a MQuaternion q will be transformed to new MQuaternion(q.x, q.z, q.y, -q.w) and a MVector3 v as a new MVector3(v.x, v.z, v.y). The service performs all transformations automatically when called in the following fashion: 

```python
tBlender = MTransform(...) # Transformation in Blender coordinate system
tMMI = service.TransformToMMI(tBlender, MDirection.Right, MDirection.Forward, MDirection.up) # Same transformation in MMI coordinate system
```

DFKI utilizes an exotic coordinate system with y as the up axis, z as the forward axis and x as the left axis as it considers rotations in a right-handed coordinate system. Thus the service transforms a MQuaternion q as a new MQuaternion(-q.x, q.y, q.z, -q.w) and a MVector3 v as a new MVector3(-v.x, v.y, v.z) by using the service as: 

```python
tDFKI = MTransform(...) # Transformation in the DFKI coordinate system
tMMI = service.TransformToMMI(tDFKI, MDirection.Left, MDirection.Up, MDirection.Forward) # Same transformation in MMI coordinate system. 
```


### Known Issues


## Technical Information

The service will be implemented based on the algorithm described in the following pseudo-code. 

```
Enum Axis: { Right, Left, Up, Down, Forward, Backwards }

LeftHanded = [ 
 [Right, Up, Forward], [Right, Backwards, Up], [Right, Down, Backwards], [Right, Forward, Down], 
 [Up, Forward, Right], [Up, Right, Backwards], [Up, Backwards, Left], [Up, Left, Foward], 
 [Forward, Right, Up], [Forward, Up, Left], [Forward, Left, Down], [Forward, Down, Right],
 [Left, Forward, Up], [Left, Up, Backwards], [Left, Backwards, Down], [Left, Down, Forward],
 [Down, Forward, Left], [Down, Right, Forward], [Down, Backwards, Right], [Down, Left, Backwards],
 [Backward, Up, Right], [Backward, Left, Up], [Backward, Down, Left], [Backward, Right, Down]
]

AxisFactors = { Right: 1, Left: -1, Up: 1, Down: -1, Forward: 1, Backwards: -1 }

// This function transfers the transform T for a specific coordinate system to the unity system
// Axis:
//    defines the directions of x, y, and z components of the Transform
//    E.g. if x points to the right, y upwards and z forwards axis definitions would be [Right, Up, Forward]. 
//    If x points forwards, y right and z upwards, the axis defintions would be [Forward, Right, Up]. 
//    While Up and Right are quite natural, forward in the Unity coordinate system is considered to point into the screen. 
//    
//    In order to get your own coordinate system, consider your world orientation and define for each axis 
//    whether it is pointing up or down, left or right and forward or backwards. 
// 
//    The handedness of the coordinate system
//    (e.g. right / left handed) is derived from the axis defintions. For example,
//    [Right, Up, Forward] is always left handed, while [Left, Up, Forward] is right handed. 
//    
ToUnity(t : MTransform, Axis : [direction, direction, direction]):
    float qx, qy, qz, qw; // values for the new MQuaternion in Unity coordinate system
    float vx, vy, vz; // values for the new MVector3 in Unity Coordinate System
    float[] q = t.Rotation.ToArray();
    float[] v = t.Translation.ToArray();
    for i in [0,1,2]:
      if Axis[i] == Right | Left:
         qx = AxisFactors[ Axis[i] ] * q[i];
         vx = AxisFactors[ Axis[i] ] * v[i];
      if Axis[i] == Up | Down:
         qy = AxisFactors[ Axis[i] ] * q[i];
         vy = AxisFactors[ Axis[i] ] * v[i];
      if Axis[i] == Forward | Backward:
         qz = AxisFactors[ Axis[i] ] * q[i];
         vz = AxisFactors[ Axis[i] ] * v[i];
    if Axis in LeftHanded:
      qw = qw[4]
    else:
      qw = -qw[4]
    return MTransform(MQuaternion(qx, qy, qz, qw), MVector3(vx, vy, vz));


FromUnity(t : MTransform, Axis : [direction, direction, direction]): 
    float[] q = float[4]; // values for the new MQuaternion in Unity coordinate system
    float[] v = float[3]; // values for the new MVector3 in Unity Coordinate System
    float qx = t.Rotation.x, qy = t.Rotation.y, qz = t.Rotation.z, qw = t.Rotation.w;
    float vx = t.Translation.x, vy = t.Translation.y, vz = t.Translation.z;

    for i in [0,1,2]:
      if Axis[i] == Right | Left:
         q[i] = AxisFactors[ Axis[i] ] * qx;
         v[i] = AxisFactors[ Axis[i] ] * vx;
      if Axis[i] == Up | Down:
         q[i] = AxisFactors[ Axis[i] ] * qy;
         q[i] = AxisFactors[ Axis[i] ] * vy;
      if Axis[i] == Forward | Backward:
         q[i] = AxisFactors[ Axis[i] ] * qz;
         v[i] = AxisFactors[ Axis[i] ] * vz;
   if Axis in LeftHanded:
      q[3] = qw;
   else:
      q[3] = -qw;

   return MTransform(MQuaternion(q[0], q[1], q[2], q[3]), MVector3(v[0], v[1], v[2]))

```


## Licensing
Service is planned to be provided as open source using MIT license (Daimler recommendation).