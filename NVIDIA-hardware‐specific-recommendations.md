# NVIDIA-only systems

| Architecture     | Drivers         | Kargs                        |
|------------------|-----------------|------------------------------|
| Ada Lovelace     | nvidia-open     |     Standard<sup>‡</sup>     |
| Ampere           | nvidia-open     |     Standard<sup>‡</sup>     |
| Turing           | nvidia-open     |     Standard<sup>‡</sup>     |
| Volta            | nvidia (closed) |     Standard<sup>‡</sup>     |
| Pascal           | nvidia (closed) |     Standard<sup>‡</sup>     |
| Maxwell          | nvidia (closed) |     Standard<sup>‡</sup>     |
| Kepler and older | nouveau         |       None                   |


# Optimus systems

| Architecture     | Drivers         | Kargs                                           |
|------------------|-----------------|-------------------------------------------------|
| Ada Lovelace     | nvidia-open     |     Standard<sup>‡</sup>                        |
| Ampere           | nouveau         |     No-IOMMU<sup>*</sup> + GSP<sup>⸸</sup>      |
| Turing           | nouveau         |     No-IOMMU<sup>*</sup> + GSP<sup>⸸</sup>      |
| Volta            | nvidia (closed) |     Standard<sup>‡</sup>                        |
| Pascal           | nvidia (closed) |     Standard<sup>‡</sup>                        |
| Maxwell          | nvidia (closed) |     Standard<sup>‡</sup>                        |
| Kepler and older | nouveau         |       No-IOMMU<sup>*</sup>                      |

# Karg sets

## Standard<sup>‡</sup>
```
rd.driver.blacklist=nouveau
modprobe.blacklist=nouveau
nvidia-drm.modeset=1
nvidia-drm.fbdev=1
```


## No-IOMMU<sup>*</sup>
```
nouveau.config=NvGspRm=1
intel_iommu=off
amd_iommu=off
```

## Nouveau GSP<sup>⸸</sup>
```
nouveau.config=NvGspRm=1
```

