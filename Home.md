
### Direction Definition

* Rotation direction follows **<ins>right-hand rule</ins>**.

| file | part | x   | y   | z   | notes |
| :-- | :-- | :-- | :-- | :-- | :-- |
| MMD/PMXE | translation | model&#x2011;leftward | model&#x2011;upward | model&#x2011;frontward |  |
| vmd file | bone translation | model&#x2011;leftward | model&#x2011;upward | model&#x2011;backward | left&#x2011;handed&nbsp;system |
| vmd file | camera translation | model&#x2011;leftward | model&#x2011;upward | model&#x2011;backward | left&#x2011;handed&nbsp;system |
| | | | | |
| MMD/PMXE | rotation<br>(euler angles direction) | model&#x2011;rightward | model&#x2011;upward | model&#x2011;backward | order:&nbsp;body&#x2011;y&#x2011;x&#x2011;z<br>(yaw&#x2011;pitch&#x2011;roll) |
| vmd file | bone rotation <br>(quaternion&nbsp;axis&#x2011;angle) | model&#x2011;rightward | model&#x2011;downward | model&#x2011;frontward | |
| vmd file | camera rotation<br>(euler angles direction) | model&#x2011;leftward | model&#x2011;upward | model&#x2011;backward | order:&nbsp;body&#x2011;y&#x2011;x&#x2011;z<br>(yaw&#x2011;pitch&#x2011;roll) |

