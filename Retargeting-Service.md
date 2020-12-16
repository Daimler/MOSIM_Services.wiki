# Retargeting Service

## Overall Data
| Property             |  Values |
| --- | ------ |
| Name                 | Retargeting Service |
| Nature               | Service transfers motion from and to a predefined skeleton and the intermediate skeleton. |
| Programming Language | C# |
| Development Tools    | Visual Studio 2017 |
| Additional Libraries | Newtonsoft.JSON |
| Databases            | - |
| License              | Apache 2 License after publication |

## Functionalities

The retargeting service transfers motion from a predefined skeleton to the MMI intermediate skeleton and from the MMI intermediate skeleton to the predefined skeleton. In order for the service to work, the service has to be setup with a reference posture of the target/source avatar. 

### Interface

```javascript
service MRetargetingService extends MMIServiceBase
{
    avatar.MAvatarDescription SetupRetargeting(1:avatar.MAvatarPosture globalTarget),
    avatar.MAvatarPostureValues RetargetToIntermediate(1:avatar.MAvatarPosture globalTarget),
    avatar.MAvatarPosture RetargetToTarget(1:avatar.MAvatarPostureValues intermediatePostureValues),
}
```

The service provides two interfaces to retarget to the intermediate skeleton and from the intermediate skeleton. Before retargeting, the SetupRetargeting function has to be called. It expects a MAvatarPosture, but in global coordinate system. It expects all MVector3 and MQuaternion in the MJoint class to define positions and rotations in global rather than in joint local space. The posture should display a reference posture in T-Pose, ideally configured with the Retargeting Configurator Tool. In any other case, the global position and rotation of each joint should be provided in global space as well as the reference joint in the intermediate skeleton using the MJoint.Type field. As a result, the service returns the corresponding MAvatarDescription of the intermediate skeleton representation of the provided reference avatar. 
After setting up the retargeting service, both retargeting interfaces can be used. 

The RetargetToIntermediate interface expects the current users Avatar pose as a global MAvatarPosture. Similar to the configuration, users of this service thus can simply exchange the position and rotation field in the reference posture with the current global joint rotation and position. As a result, the service returns MAvatarPostureValues in the intermediate skeleton representation, which can be sent to the CoSimulator.

The RetargetToTarget interface expects MAvatarPostureValues in the intermediate skeleton representation as an input. As a result it provides a global MAvatarPosture. All mapped joints position and rotation fields contain global joint positions and rotations for joints in the users Avatar. Joints, which are not mapped, are not animated. The user of this service has to interpolate non-mapped joints internally. 

All rotations and translations are considered to be in the MMI coordinate system. The avatar is considered to face in the direction of the z-axis. 

### Examples

```csharp

List<MJoint> jointList; // joint list containing all joints of the users avatar. 
MJoint exampleReferenceJoint = new MJoint();
exampleReferenceJoint.Name = "AvatarHead"; // name in the users avatar
exampleReferenceJoint.Type = MJointType.Head; // reference to the intermediate skeleton joint
exampleReferenceJoint.Position = globalPosition; // global position of the avatar joint in reference posture
exampleReferenceJoint.Rotation = globalRotation; // global rotation of the avatar joint in reference posture
exampleReferenceJoint.Parent = "neck"; // optional parent in users avatar
jointList.Add(exampleReferenceJoint); // proceed for all joints
MAvatarPosture referencePosture = new MAvatarPosture("MyAvatarName", jointList); 

MAvatarDescription avatarDesc = service.SetupRetargeting(referencePosture);

posture = referencePosture.Copy();
// update reference posture joint positions and rotations according to the current animation frame

// transfer current posture to intermediate skeleton
MAvatarPostureValues intermediateSkeletonPose = service.RetargetToIntermediate(posture);

```

### Known Issues

If the reference Posture is not complying to the expected T-Pose, the retargeting performance can drop significantly. Thus it is recommended to configure and test the reference posture in the Retargeting Configuration Tool. 

The retargeting does not consider differences in scale between skeletons. Only the MMUs know the semantics of the motions and thus have to scale the animation to the target avatars size accordingly. 

## Technical Information

More in-depth technical information as well as an extensive evaluation is going to be published in a scientific paper. 

## Licensing

We are planning to publish the retargeting solution in a scientific paper. After publication, the service is planned to be published with the Apache 2 license. 