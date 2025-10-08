# Classes
## `Object`
### Source Code:
1. [Source](https://github.com/MeFiddzy/RCE/blob/main/include/rce/object.cpp)
2. [Declaration](https://github.com/MeFiddzy/RCE/blob/main/include/rce/object.h)
### Members: <br>
- position (`m_position`, `Vector2`)
- rotation (`m_rotation`, `float`)
- scale (`m_scale`, `float`)
- tint (`m_color`, `Color`)
- z order (`m_zOrder`, `uint32_t`)
- last frame position (`m_lastPosition`, `Vector2`)
- last frame rotation (`m_lastRotation`, `float`)
- last frame scale (`m_lastScale`, `float`)
- components (`m_componets` `std::vector<std::shared_ptr<rce::IObjectComponent>>`)
### Methods: <br>
1. Getters:
- `[[nodiscard]] const Vector2& getPosition() const;`
- `[[nodiscard]] const Texture2D& getTexture() const;`
- `[[nodiscard]] float getRotation() const;`
- `[[nodiscard]] float getScale() const;`
- `[[nodiscard]] const Color& getColor() const;`
- `[[nodiscard]] float getDeltaScale() const;`
- `[[nodiscard]] float getDeltaRotation() const;`
- `[[nodiscard]] Vector2 getDeltaPosition() const;`
- `[[nodiscard]] auto getComponents(); /// auto = std::vector<std::shared_ptr<IObjectComponent>>`
- `uint32_t getZOrder() const;`
2. Setters:
- `void setPosition(const Vector2 &mCoords);`
- `void setTexture(const Texture2D &mTexture);`
- `void setRotation(float mRotation);`
- `void setScale(float mScale);`
- `void setTint(const Color &mColor);`
- `void setZOrder(uint32_t zOrder);`
3. Component Methods
- `void addComponent(std::unique_ptr<IObjectComponent> component);`
- `template<typename Component> [[nodiscard]] bool hasComponent() const;`
- `template<typename Component> [[nodiscard]] std::weak_ptr<Component> getComponent() const;`
