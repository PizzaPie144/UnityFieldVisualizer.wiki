Create an Instance of FieldVisualizer Class and assign the target object (Object to be observed).
Invoke the VisualizeFields method in OnGUI method of any CustomEditor/Inspector.

Available options include, debugOn to print unsuported types, errorsOn to throw errors normaly, nonPublic to present all fields, bindingflags for finite manipulation of fields presented.

Required References .Net 3.5 (Unity subset), UnityEngine, UnityEditor. (tested on 2017 LTS version)