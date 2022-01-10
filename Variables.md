## Variables in code
Property block which is exposed in inspector on the material

```HLSL
Properties
{
    myColor ("Color", Color) = (1,1,1,1)
    myRange ("Range", Range(0,5)) = 1         //makes a slider
    myTexture ("Texture", 2D)) = "white" {}   //"bump" for normal maps
    myCube ("Cubemap", CUBE)) = "" {}         //used for skyboxes mainly
    myFloat ("Float", Float) = 0.5
    myVector ("Vector", Vector) = (0.5,1,1,1) //can't be 2 or 3 values, require work around with custom editors
}
```
Variables in CG

**Names have to match from properties!**
```HLSL
fixed4 myColor;
half myRange;        //can be float or fixed too
sampler2D myTex;
samplerCUBE myCube;
float myFloat;
float4 myVector;     //can declare as float2 or float3 but that will not effect inspector view
```
## Variable sizes

`Float` A float is a full 32-bit precision value and is the slowest of the three 
different types we see here. It also has its corresponding values of float2, float3, 
and float4.

`Half` The half variable type is a reduced 16-bit floating point value and is suitable to 
store UV values and color values and is much faster than using a float value. It has its 
corresponding values like the float type, which are half2, half3, and half4.

`Fixed` A fixed value is the smallest in size of the three types, but can be used for 
lighting calculations and colors and has the corresponding values of fixed2, 
fixed3, and fixed4.

## Vector access
You can access color or vector with xyz or rgb it doesn't matter which you prefer

```HLSL
float4 myVector;
myVector.x = myVector.r;
myVector.y = myVector.g;
myVector.z = myVector.b;
myVector.w = myVector.a;
```

Multiple variables
```HLSL
myVector.xy;
myVector.xz;
myVector.gb;
myVector.bgb;

myVector.xyzw;
myVector.rgba;
//cant be myVector.xgbw or similar
```
