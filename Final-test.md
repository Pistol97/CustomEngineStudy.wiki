# 주요 변경 사항
## Composite Design Pattern 적용 [5c88763](https://github.com/Pistol97/CustomEngineStudy/commit/5c887631122975e08c3ec1e6d04e57cd90302746)

### Component, Composite
Component 역할을 하는 Object

Scene Graph 구조를 이루기 위해 Object의 생성자에서 진행하던 Renderer에 객체 등록 코드 삭제   
이는 Composite 객체 생성시에 Renderer에 개별적으로 등록하여 진행한다.

Composite 역할을 하는 RendererbleObject
```C++
class RenderableObject : public Object
{
public:
	RenderableObject();
	~RenderableObject();

	void AddObject(Object* obj);

	virtual void Clean() override;

protected:
	virtual void Init();
	virtual void Update() override;
	virtual void Draw();
	virtual void End();

	void IndexVBO();
	void LoadVBO();
	GLuint Texture;

	glm::mat4 ModelMatrix;

private:
	std::vector<Object*>* table;
};
```

main.cpp에서의 사용
```C++
int main(void)
{
	Camera* camera = new Camera(0.0f, 1.0f, 15.0f);

	RenderableObject* cube = new Cube();
	RenderableObject* player = new Player();

	player->AddObject(cube);
	Renderer::Instance()->RegisterObject(player);
(...)
}
```
![[Graph]](https://imgur.com/QhYICe7.png)

Renderer에 등록되지 않은 Cube는 Composite Pattern이 의도한 구조에 의해 Player에서 동작이 이루어진다.

## 플레이어 카메라 [**3c041ee**](https://github.com/Pistol97/CustomEngineStudy/commit/3c041ee76efd325ec2c2dc9470848c2e2d9e816a)

### 플레이어와 카메라 연동

플레이어 이동에 맞춰 카메라 위치 연동
```C++
void Player::Update()
{
	move = glm::mat4(1.0f);

	position = glm::vec3(0.0f, 0.0f, 0.0f);

	// Move forward
	if (glfwGetKey(Renderer::Instance()->GetWindow(), GLFW_KEY_W) == GLFW_PRESS)
	{
		position += InputManager::Instance()->GetDirection() * move_speed;

	}
	// Move backward
	if (glfwGetKey(Renderer::Instance()->GetWindow(), GLFW_KEY_S) == GLFW_PRESS)
	{
		position -= InputManager::Instance()->GetDirection() * move_speed;
	}
	// Strafe right
	if (glfwGetKey(Renderer::Instance()->GetWindow(), GLFW_KEY_D) == GLFW_PRESS)
	{
		position += InputManager::Instance()->GetRight() * move_speed;
	}
	// Strafe left
	if (glfwGetKey(Renderer::Instance()->GetWindow(), GLFW_KEY_A) == GLFW_PRESS)
	{
		position -= InputManager::Instance()->GetRight() * move_speed;
	}

	camera->SetPositon(position);

	move = glm::translate(move, position);
	
	ModelMatrix = move * ModelMatrix;

	RenderableObject::Update();
}
```
