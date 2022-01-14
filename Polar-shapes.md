# Signed distance fields

Fragment: 
```HLSL
float sdf = length(abs(i.uv) - 0.5);

//Output colour
float t = step(sdf, Size);
fixed4 col = lerp(ColorA, ColorB, t);
return col;
```

# Polar coordinates conversion 
Vertex: 
```HLSL 
o.uv = v.uv * 2 - 1;
```
Fragment: 
```HLSL
float r = UNITY_TWO_PI;
float a = atan2(i.uv.x , i.uv.y);
float t = ShapeFunction(a);

//outputing colored shape                
float3 col = 1 - smoothstep(t, t, r);
col = lerp(ColorA, ColorB, col);
return fixed4(col, 1);
```
# Shape functions
```HLSL
y = cos(x * 3.0);
y = abs(cos(x * 3.0));
y = abs(cos(x * 2.5)) * 0.5 + 0.3;
y = abs(cos(x * 12.) * sin(x * 3.0)) * 0.8 + 0.1;
y = smoothstep(-0.5, 1.0, cos(x * 10.0)) * 0.2 + 0.5;
```

# Polygon functions

```HLSL
float r = UNITY_TWO_PI / float(Size);
float a = atan2(i.uv.x , i.uv.y) + UNITY_PI;

float t = cos(floor(0.5f + a / r) * r - a) * length(i.uv);
float3 col = 1 - smoothstep(0.4, 0.4, t);
col = lerp(ColorA, ColorB, col);
return fixed4(col, 1);
```