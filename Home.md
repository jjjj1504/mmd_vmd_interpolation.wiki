
### Direction Definition

| file | part | x   | y   | z   | notes |
| :-- | :-- | :-- | :-- | :-- | :-- |
| MMD / PMXE UI | translation | model-leftward | model-upward | model-frontward |  |
| vmd file | bone translation | model-leftward | model-upward | model-backward | left-handed system |
| vmd file | camera translation | model-leftward | model-upward | model-backward | left-handed system |
| | | | | |
| MMD / PMXE UI | rotation<br>(euler angles direction) | model-rightward | model-upward | model-backward | order: body-y-x-z<br>(yaw-pitch-roll) |
| vmd file | bone rotation <br>(quaternion axis-angle direction) | model-rightward | model-downward | model-frontward | |
| vmd file | camera rotation<br>(euler angles direction) | model-leftward | model-upward | model-backward | order: body-y-x-z<br>(yaw-pitch-roll) |
