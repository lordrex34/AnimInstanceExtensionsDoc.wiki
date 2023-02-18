# Welcome
Welcome to the AnimInstanceExtensions wiki!

# Information
AnimInstanceExtensions is an Unreal Engine plugin which provides powerful utilities to extend your AnimInstanceBlueprint.

The current feature set focuses on anim instance based bone deformation such as scaling, translation, rotation.

# Marketplace URL
[Unreal Engine Marketplace](https://www.unrealengine.com/marketplace/en-US/product/animinstanceextensions)

## Supported Modes
* **LIVE:** The live mode let's you bind certain variables from the Animation Blueprint by variable name that you can live update during runtime. For example you want to increase the hands of your character while moving, you can do that.
* **DataTable:** The datatable mode let's you use a group of bone modifications inside your AnimBP stored in a DataTable you specified.
* **Simple:** If you don't need live variables, nor datatables you can simply specify all the scales, rotations, translations of the bones you need in a simple array.

Each modes have an example inside the asset. If you have questions please reach out: rex.marketplace@gmail.com

## Feature List
* 3 different modes (listed/explained above): Live, DataTable, Simple
* Bone Modification support: Scaling, Rotating, Translation
* One parent AnimInstance class written in C++ (ExtendedAnimInstance)
* One AnimNode written in C++ (AnimNode_AnimInstanceExtender)
* VectorVariables for LiveMode passed to the AnimNode
* RotatorVariables for LiveMode passed to the AnimNode
* DataTable to store static bone modification data for AnimBP
* Grouping of specific bone modification presets for AnimBP (such as BigHands, BigFoot, HeadlessKnight, etc.)
* Simple array to store bone modification data for AnimBP (if you don't want datatables)
* Provided example Mannequin setup in the ThirdPerson demo map for preset to demonstrate the power of the asset
