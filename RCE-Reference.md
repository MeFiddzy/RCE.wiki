# Classes
## `Object`
### Source Code:
[Source](https://github.com/MeFiddzy/RCE/blob/main/include/rce/object.cpp)
[Declaration](https://github.com/MeFiddzy/RCE/blob/main/include/rce/object.h)
### Members: <br>
- position (`m_position`, `Vector2`)
- rotation (`m_rotation`, `float`)
- scale (`m_scale`, `float`)
- color (`m_color`, `Color`)
- z order(`m_zOrder`, `uint32_t`)
- last frame position (`m_lastPosition`, `Vector2`)
- last frame rotation (`m_lastRotation`, `float`)
- last frame scale (`m_lastScale`, `float`)
- components (`m_componnts` `std::vector<std::shared_ptr<rce::IObjectComponent>>`)
