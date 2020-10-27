![UML](https://i.imgur.com/YJUKu5A.png)

## Timer 추가

프로그램을 실행하는 순간부터의 실행시간을 기록 및 활용하는 객체

마우스 키보드 입력에 활용된다.
```C++
#ifndef TIMER_H_
#define TIMER_H_

#include "NonRenderableObject.h"

class Timer : public NonRenderableObject
{
public:
	static Timer* Instance()
	{
		if (instance == nullptr)
		{
			instance = new Timer();
		}
		return instance;
	}
	
	void Init();
	virtual void Update() override;
	void LateUpdate();
	virtual void Clean() override;

public:
	inline float GetDeltaTime() { return deltaTime; }

private:
	Timer() {}
	~Timer() {}

	static Timer* instance;

	static double lastTime;
	double currentTime;
	float deltaTime;
};

#endif // !TIMER_H_
```
## InputManager 추가

키보드 마우스 입력을 받고 입력에 대한 처리를 진행하는 객체
```C++
#ifndef INPUTMANAGER_H_
#define INPUTMANAGER_H_

#include "glm/gtc/matrix_transform.hpp"

#include "NonRenderableObject.h"

class Player;

class InputManager : public NonRenderableObject
{
public:
	static InputManager* Instance()
	{
		if (instance == nullptr)
		{
			instance = new InputManager();
		}
		return instance;
	}

	void InputControl(Player* player);

	virtual void Update() override;
	virtual void Clean() override;
	

public:
	inline float GetHorizontalAngle() { return horizontal_angle; }
	inline float GetVerticaltalAngle() { return vertical_angle; }

	inline glm::vec3 GetDirection() { return direction; }
	inline glm::vec3 GetRight() { return right; }
	inline glm::vec3 GetUp() { return up; }
	

private:
	InputManager();
	~InputManager() {}
	static InputManager* instance;

	double mouse_xpos;
	double mouse_ypos;

	float mouse_speed = 0.005f;

	float horizontal_angle = 3.14f;
	float vertical_angle = 0.0f;

	glm::vec3 direction;
	glm::vec3 right;
	glm::vec3 up;
};


#endif // !INPUTMANAGER_H_
```
## Player 추가

키보드 입력을 통한 움직임을 보여준다.

```C++
#ifndef PLAYER_H_
#define PLAYER_H_

#include"glm/gtc/matrix_transform.hpp"

#include "RenderableObject.h"

class Player : public RenderableObject
{
public:
	Player(float _x, float _y, float _z);
	void Move(glm::vec3 position);

public:
	inline float GetMoveSpeed() { return move_speed; }
private:
	float move_speed = 10.0f;
};

#endif // !PLAYER_H_

```