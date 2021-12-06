## Diffuse


# Light Models

## Lambert

```HLSL
//Dot product of light direction and surface normal I = N * L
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
//Diffuse I = N * L
half NdotL = dot(o.Normal, lightDir);

//Reflection R = 2N * (N * L) - L
float3 reflection = normalize(2.0 * o.Normal * NdotL - lightDir);

//Specular S = (R*V)^p
float spec = pow(max(0, dot(reflection, viewDir)), SpecPower);
float3 finalSpec = SpecColor.rgb * spec;

//Return color I = N * L + (R * V)^p
half4 color;
color.rgb = o.Albedo * _LightColor0.rgb * max(0, NdotL) * atten + _LightColor0.rgb * finalSpec;
color.a = o.Alpha;
return color;
```

## Blinn-Phong

Same properties as Phong

```HLSL
//Diffuse max
half NdotL = max(0, dot(o.Normal, lightDir));

//Half vector H * (V + L) / (V + L)
float3 halfVector = normalize(lightDir + viewDir);

//Specular S = (N * H)^p
float NdotH = max(0, dot(o.Normal, halfVector));
float spec = pow(NdotH, SpecPower) * SpecColor;

//Return color I = N * L + (N * H)^p
half4 color;
color.rgb = o.Albedo * _LightColor0.rgb * NdotL + (_LightColor0.rgb * SpecColor * spec) * atten;
color.a = o.Alpha;
return color;
```
