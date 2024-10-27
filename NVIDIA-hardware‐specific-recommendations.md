# NVIDIA-only systems



| Architecture     | Drivers         | Kargs                        |
|------------------|-----------------|------------------------------|
| Ada Lovelace     | nvidia-open     |     Standard<sup>‡</sup>     |
| Ampere           | nvidia-open     |     Standard<sup>‡</sup>     |
| Turing           | nvidia-open     |     Standard<sup>‡</sup>     |
| Pascal           | nvidia (closed) |     Standard<sup>‡</sup>     |
| Maxwell          | nvidia (closed) |     Standard<sup>‡</sup>     |
| Kepler and older | nouveau         |       None                   |

<sup>‡</sup>Standard kargs:
```
rd.driver.blacklist=nouveau
modprobe.blacklist=nouveau
nvidia-drm.modeset=1
nvidia-drm.fbdev=1
```

# Optimus systems

