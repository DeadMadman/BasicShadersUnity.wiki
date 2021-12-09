# Transparency

Set up
```HLSL
Tags 
{
    "RenderType" = "Transparent" 
    "Queue" = "Transparent"
    "IgnoreProjector" = "True"
}

//Not render back
Pass 
{
    ZWrite On
    ColorMask 0
}

//Add to pragma
#pragma surface surf Standard alpha:fade
```

Render queue
```HLSL
Background	This render queue is rendered before any others.		1000
Geometry	Opaque geometry uses this queue.				2000
AlphaTest	Alpha tested geometry uses this queue.				2450
GeometryLast	Last render queue that is considered "opaque".			?
Transparent	Rendered after Geometry and AlphaTest, in back-to-front order.	3000
Overlay		Tmeant for overlay effects.					4000
```

# Blend types

Equation
```HLSL
finalValue = sourceFactor * sourceValue operation destinationFactor * destinationValue
```

Valid parameter values
```HLSL
Integer, range 0,7 	The render target index.
Off			Disables blending.
One			The value of this input is one. Use this to use the value of the source or the destination color.
Zero			The value of this input is zero. Use this to remove either the source or the destination values.
SrcColor		The GPU multiplies the value of this input by the source color value.
SrcAlpha		The GPU multiplies the value of this input by the source alpha value.
DstColor		The GPU multiplies the value of this input by the frame buffer source color value.
DstAlpha		The GPU multiplies the value of this input by the frame buffer source alpha value.
OneMinusSrcColor	The GPU multiplies the value of this input by (1 - source color).
OneMinusSrcAlpha	The GPU multiplies the value of this input by (1 - source alpha).
OneMinusDstColor	The GPU multiplies the value of this input by (1 - destination color).
OneMinusDstAlpha	The GPU multiplies the value of this input by (1 - destination alpha).
```
Common blend types
```HLSL
Blend SrcAlpha OneMinusSrcAlpha // Traditional transparency
Blend One OneMinusSrcAlpha // Premultiplied transparency
Blend One One // Additive
Blend OneMinusDstColor One // Soft additive
Blend DstColor Zero // Multiplicative
Blend DstColor SrcColor // 2x multiplicative
```
Not so common blend types
```HLSL
Blend OneMinusSrcColor OneMinusSrcColor //Negative (I think)
```

# Extrusion

Will have issues with vertices that are hard-edged and make them separate

Scaling would be a cheaper option

```HLSL
v.vertex.xyz += v.normal * Balloon;
```

# Time values

`_Time`	float4 Time since level load (t/20, t, t*2, t*3), use to animate things inside the shaders.

`_SinTime` float4 Sine of time: (t/8, t/4, t/2, t).

`_CosTime` float4 Cosine of time: (t/8, t/4, t/2, t).

`unity_DeltaTime` float4 Delta time: (dt, 1/dt, smoothDt, 1/smoothDt).