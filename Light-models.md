## Diffuse

## Lambert

```HLSL
//Dot product of light direction and surface normal
half NdotL = dot(o.Normal, lightDir);

//Return the color
half4 color;
color.rgb = o.Albedo * _LightColor0.rgb * (NdotL * atten);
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

## Blinn-Phong

## Anisotropic