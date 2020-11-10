# 주요 변경 사항
9주차 과제는 템플릿 메소드 패턴을 적용하여 현재 주로 사용하는 UE4와 Unity엔진의 구조와 비슷하게 사용할 수 있도록 구성하는 것이 목표


## 템플릿 메소드 패턴 적용

### Object.h
```C++
class Object : public IClean, public IUpdater
{
public:
	Object();

	inline void Object_Init() { Init(); }
	inline void Object_Draw() { Draw(); }
	inline void Object_Update() { Update(); }
	inline void Object_End() { End(); }

	virtual void Clean() override {}
	virtual ~Object() {}

protected:
	virtual void Init() {}
	virtual void Draw() {}
	virtual void Update() override {}
	virtual void End() {}
};
```
Templete Method Pattern의 Templete Method를 제공해줄 Object 객체 설계
Templete Method는 내부 정의가 간략한 관계로 inline 키워드를 사용하였다.

```C++
Object::Object()
{
	Renderer::Instance()->RegisterObject(this);
}
```
생성된 오브젝트는 생성과 동시에 객체 렌더링 역할을 하는 Renderer에 등록된다.

**주의해야할 점으로 자식의 생성자를 선언 및 정의하여 사용하는 일이 없어야 한다.**   
객체의 생성시기를 명확하게 하여 의도된 구조를 어지럽히지 않고 런타임내에서 발생할 수도 있는 알 수 없는 오류를 사전에 차단하기 위함이다. 그렇기에 생성과 관련된 내용은 Init()메소드를 통해 정의하여 사용하는 것이 바람직하다. 유니티 생명주기를 참고하면 이를 이해하는데 도움이 된다.

RenderableObject와 NonRenderableObejct는 Object를 부모로 상속한다.
### RenderableObject
```C++
class RenderableObject : public Object
{
public:
	RenderableObject();

	virtual void Clean() override;

protected:
	virtual void Init() {}
	virtual void Update() override {}
	virtual void Draw() {}
	virtual void End() {}

	void IndexVBO();
	void LoadVBO();

	void SetMesh(const char* path);
	void SetTexture(const char* path);
	void Rotate(float degree);

	void Render();

	bool getSimilarVertexIndex_fast
	(
		PackedVertex& packed,
		std::map<PackedVertex, unsigned short>& VertexToOutIndex,
		unsigned short& result
	);
}
```

### NonRenderableObejct
```C++
class NonRenderableObject : public Object
{
public:
	virtual void Init() {}
	virtual void Update() override {}
	virtual void End() {}

	virtual void Clean() override {}
};
```

각각의 객체들은 모두 Renderer에서 실행된다.

### Renderer
```C++
void Renderer::Init(int width, int height, const char* title_name)
{
(...)
	for (
		std::vector<Object*>::iterator it = objects.begin();
		it != objects.end();
		++it
		)
	{
		(*it)->Object_Init();
	}
}

void Renderer::Draw()
{
(...)
	for (
		std::vector<Object*>::iterator it = objects.begin();
		it != objects.end();
		++it
		)
	{
		(*it)->Object_Draw();
	}
}

void Renderer::Update()
{
	for(
		std::vector<Object*>::iterator it = objects.begin();
		it != objects.end();
		++it	
		)
	{
		(*it)->Object_Update();
	}
}

void Renderer::Clean()
{
	for (
		std::vector<Object*>::iterator it = objects.begin();
		it != objects.end();
		++it
		)
	{       //종료 직전의 메소드 처리후 정리 메소드 실행
		(*it)->Object_End();
		(*it)->Clean();
	}
}

```

### main에서의 구현
```C++
	Player* player = new Player();
	Cube* cube = new Cube();

	Renderer::Instance()->Init(1024, 768, "Custom Architecture");

	while (glfwGetKey(Renderer::Instance()->GetWindow(), GLFW_KEY_ESCAPE) != GLFW_PRESS &&
		glfwWindowShouldClose(Renderer::Instance()->GetWindow()) == 0)
	{
		//최대 300프레임
		if (Timer::Instance()->IsRenderTime())
		{
			Renderer::Instance()->Draw();
		}

		//최대 30프레임
		if (Timer::Instance()->IsUpdateTime())
		{
			InputManager::Instance()->InputControl(player);
			Renderer::Instance()->Update();
		}

		//camera->MouseView(Renderer::Instance()->GetWindow());
	}

	Renderer::Instance()->Clean();
```

### 왜 Rendererble과 NonRenderable을 모두 Renderer에서 실행하는가?

두 Object 모두 로직 구현을 위한 메소드 Update를 갖고 있다.   
두 Object가 담당한 역할은 전혀 다르지만 하나의 매니저를 통해 관리하면서 얻는 편리성을 얻고, 별개의 실행시기를 갖지 않고 동시에 같은 시기에 실행될 수 있도록 하기 위함이다.

# 그 외 변경 사항

Timer객체에 렌더 프레임 제한을 위한 메소드 추가 [**2bed02d**](https://github.com/Pistol97/CustomEngineStudy/commit/2bed02d72dac88a84a39ca3d0f2a5b6f36b84c1d)

프로그램 구조가 변경됨에 따라 Renderer와 RenderableObject에서 사용되던 불필요한 Getter, Setter 메소드 정리