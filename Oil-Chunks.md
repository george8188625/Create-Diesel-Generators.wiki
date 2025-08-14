**Oil Chunks** are chunks that contain underground **Crude Oil** deposits, available for extraction by **Pumpjacks**.

> [!NOTE]
>
> the following information is applies to versions `1.3.3+`

### **Oil Generation:**

By default, every chunk in the world may contain oil, the amount is determined through procedural generation, combined with biome influence.

Oil chunks will generate on existing worlds.


### **Oil Ranges:**
- **Normal Biomes:** 4,000B - 14,218B
- **High Oil Biomes:** 4,000B - 21,875,000B

### **Bottomless Oil Chunks:**

Oil chunk generated above 10,000B are considered infinite.


### **Oil Amount Calculation:**

```
0.0 ≤ n ≤ 1.25

high oil biome?
 m = 14,000,000
else
 m = 9,100,000

a = n² x m

a < 4,000,000?
 a = 0
a > 10,000,000?
 a = ∞
```

### **High Oil Biomes:**
- Savannas
- Deserts
- Badlands
- Plains
- Oceans