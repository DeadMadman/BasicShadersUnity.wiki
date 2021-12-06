## Diffuse

## Lambert

```HLSL
//Dot product of light direction and surface normal
half NdotL = dot(o.Normal, lightDir);

//Return the color
half4 color;
color.rgb = o.Albedo * _LightColor0.rgb * (NdotL * atten);
color.a = o.Alpha;
return color;
```

## Toon

Just add one line to the Lambert

Requires grayscale ramp image

```HLSL
//Remap NdotL to the value of the ramp map
NdotL = text2D(RampTex. fixed2(NdotL, 0.5));
```
Can be also made using a slider with values

```HLSL
//Snap instead
half NdotL = floor(NdotL * CelShadingLevels) / (CelShadingLevels - 0.5);
```

## Phong specular

Properties:

```HLSL
DiffuseColor ("DiffuseColor ", Color) = (1,1,1,1)
MainTex ("MainTex", 2D) = "white" {}

SpecColor ("SpecColor", Color) = (1,1,1,1)
SpecPower ("SpecPower", Range(0, 30)) = 1
```
Function:

```HLSL
//Reflection
half NdotL = dot(o.Normal, lightDir);
float3 reflection = normalize(2.0 * o.Normal * NdotL - lightDir);

//Specular
float spec = pow(max(0, dot(reflection, viewDir)), SpecPower);
float3 finalSpec = SpecColor.rgb * spec;

//Return color
half4 color;
color.rgb = o.Albedo * _LightColor0.rgb * max(0, NdotL) * atten + _LightColor0.rgb * finalSpec;
color.a = o.Alpha;
return color;
```

## Blinn-Phong

## Anisotropic