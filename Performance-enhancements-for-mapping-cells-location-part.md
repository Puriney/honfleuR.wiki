Main functions for [projecting each cell into its proper location](http://www.satijalab.org/tutorial3.html): 

- `initial_mapping`
- `refined_mapping`

# Results

## `init_mapping`: 2X of original spped

![init_mapping](https://cloud.githubusercontent.com/assets/1233372/12220292/a0c43780-b73a-11e5-8603-a59360b56213.png)

```
Unit: seconds
    expr       min        lq     mean    median        uq       max neval
  seurat 11.298908 11.341665 11.48121 11.388175 11.480757 12.323634    10
 serrat2  5.436292  5.478901  5.51957  5.492369  5.503693  5.694146    10
```

## `refined_mapping`: 18X of original speed

![refined_mapping](https://cloud.githubusercontent.com/assets/1233372/12220293/a42888c2-b73a-11e5-9e8b-e2d710aac1e3.png)

```
Unit: seconds
    expr       min        lq      mean    median        uq       max
  seurat 98.613388 98.637431 98.835736 98.702349 99.057885 99.167626
 serrat2  5.282031  5.327393  5.367238  5.335746  5.401468  5.489553
 neval
     5
     5
```

---

See commit b33fa36770a20951a17444b080939486f01a7a22