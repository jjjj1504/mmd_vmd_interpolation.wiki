
### Direction Definition

* All directions are **<ins>based on model itself</ins>** instead of user.
* Rotation direction follows **<ins>right-hand rule</ins>**.

| file | part | x   | y   | z   | notes |
| :-- | :-- | :-- | :-- | :-- | :-- |
| MMD/PMXE | translation |leftward | upward | frontward |  |
| vmd file | bone translation | leftward | upward | backward | left&#x2011;handed&nbsp;system |
| vmd file | camera translation | leftward | upward | backward | left&#x2011;handed&nbsp;system |
| | | | | |
| MMD/PMXE | rotation<br>(euler angles direction) | rightward | upward | backward | order:&nbsp;body&#x2011;y&#x2011;x&#x2011;z<br>(yaw&#x2011;pitch&#x2011;roll) |
| vmd file | bone rotation <br>(quaternion&nbsp;axis&#x2011;angle) | rightward | downward | frontward | |
| vmd file | camera rotation<br>(euler angles direction) | leftward | upward | backward | order:&nbsp;body&#x2011;y&#x2011;x&#x2011;z<br>(yaw&#x2011;pitch&#x2011;roll) |

