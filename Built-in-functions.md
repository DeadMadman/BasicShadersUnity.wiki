# Time values

`_Time`	float4 Time since level load (t/20, t, t*2, t*3), use to animate things inside the shaders.

`_SinTime` float4 Sine of time: (t/8, t/4, t/2, t).

`_CosTime` float4 Cosine of time: (t/8, t/4, t/2, t).

`unity_DeltaTime` float4 Delta time: (dt, 1/dt, smoothDt, 1/smoothDt).