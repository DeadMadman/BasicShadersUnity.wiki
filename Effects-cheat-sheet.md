# Vertex

## Extrusion

Will have issues with vertices that are hard-edged and make them separate

Scaling would be a cheaper option

```HLSL
v.vertex.xyz += v.normal * Balloon;
```
