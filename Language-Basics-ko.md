# 언어 기초

[[English|Language-Basics]] | [[繁體中文|Language-Basics-zh-TW]] | [[日本語|Language-Basics-ja]] | **한국어**

BIT8_CLI는 게임 스크립트에 **Lua 5.4**를 사용합니다.

게임 스크립트는 일반적으로 `.b8` 확장자를 사용합니다. BIT8_CLI는 Lua의 `function` 대신 `func`를 사용하는 등의 편리한 문법도 지원합니다.

이 가이드에서는 간단한 게임을 만드는 데 필요한 언어 기능을 소개합니다.

## 첫 번째 스크립트

`main.b8` 파일을 만듭니다.

```lua
func init()
    x = 32
    y = 32
end

func update()
end

func draw()
    cls(0)
    pix(x, y, 7)
end
```

프로젝트를 실행합니다.

```bash
bit8 run .
```

화면 중앙 부근에 하나의 픽셀이 그려집니다.

## 함수

Lua에서는 일반적으로 `function` 키워드를 사용하여 함수를 정의합니다.

BIT8_CLI에서는 `func`도 사용할 수 있습니다.

```lua
func greet()
    print("Hello, BIT8_CLI!")
end
```

이는 다음 Lua 코드와 같습니다.

```lua
function greet()
    print("Hello, BIT8_CLI!")
end
```

두 문법 모두 BIT8_CLI 스크립트에서 사용할 수 있습니다.

함수는 인수를 받고 값을 반환할 수 있습니다.

```lua
func add(a, b)
    return a + b
end

result = add(5, 3)
```

## 변수

Lua 변수에는 명시적인 자료형 선언이 필요하지 않습니다.

```lua
x = 10
speed = 2
name = "Player"
alive = true
```

지역 변수에는 `local`을 사용합니다.

```lua
local score = 0
```

Lua는 숫자, 문자열, 불리언, 테이블, 함수 등 다양한 자료형을 지원합니다.

## 조건문

`if`, `elseif`, `else`를 사용합니다.

```lua
health = 5

if health <= 0 then
    print("Game Over")
elseif health < 3 then
    print("Low Health")
else
    print("Ready")
end
```

Lua에서는 조건 뒤에 `then`을 작성하고 `end`로 블록을 닫습니다.

## 반복문

숫자 `for` 반복문:

```lua
for i = 1, 5 do
    print(i)
end
```

`while` 반복문:

```lua
local count = 0

while count < 5 do
    count = count + 1
end
```

## 테이블

Lua 테이블에는 여러 값을 저장할 수 있습니다.

```lua
player = {
    x = 32,
    y = 32,
    health = 10
}
```

필드는 다음과 같이 접근할 수 있습니다.

```lua
player.x = player.x + 1
```

테이블은 게임 데이터를 정리하는 데 자주 사용됩니다.

## 게임 라이프사이클

기본적인 BIT8_CLI 게임은 세 가지 라이프사이클 함수를 사용합니다.

```lua
func init()
end

func update()
end

func draw()
end
```

### `init()`

게임 초기화 시 실행됩니다.

초기값을 설정하는 데 사용합니다.

### `update()`

시뮬레이션 업데이트 시 실행됩니다.

BIT8_CLI는 고정 **30 Hz** 시뮬레이션을 사용합니다.

이동, 입력 및 게임 로직을 처리합니다.

### `draw()`

현재 게임 상태를 그립니다.

그리기 명령은 일반적으로 여기에 작성합니다.

## 그리기

화면을 지웁니다.

```lua
cls(0)
```

픽셀을 그립니다.

```lua
pix(32, 32, 7)
```

채워진 사각형을 그립니다.

```lua
rectfill(10, 10, 20, 20, 7)
```

BIT8_CLI는 고정된 64×64 게임 framebuffer를 사용합니다.

## 입력

`btn()`을 사용하여 버튼이 계속 눌려 있는지 확인할 수 있습니다.

```lua
if btn(LEFT) then
    x = x - 1
end
```

사용할 수 있는 버튼 상수:

```text
UP
DOWN
LEFT
RIGHT
A
B
```

`btnp()`는 버튼을 계속 누르고 있는 상태가 아니라 새롭게 눌린 이벤트를 확인합니다.

## 움직이는 픽셀

다음 예제는 변수, 입력 및 그리기를 결합합니다.

```lua
func init()
    x = 32
    y = 32
end

func update()
    if btn(LEFT) then
        x = x - 1
    end

    if btn(RIGHT) then
        x = x + 1
    end

    if btn(UP) then
        y = y - 1
    end

    if btn(DOWN) then
        y = y + 1
    end
end

func draw()
    cls(0)
    pix(x, y, 7)
end
```

저장한 뒤 실행합니다.

```bash
bit8 run .
```

## Main Script와 Node Script

BIT8_CLI는 Main Script와 Node Script를 모두 지원합니다.

Main Script는 게임 전체를 관리합니다.

Node는 자체 스크립트와 실행 상태를 가질 수 있습니다.

Node Script에서는 `self`를 사용하여 해당 Node에 접근할 수 있습니다.

예:

```lua
func update()
    self.x = self.x + 1
end
```

자세한 내용은 [[Node|Nodes-ko]] 페이지를 참고하세요.

> **Main은 게임을 구성하고, Node는 게임 안에서 살아갑니다.**

## 다음 단계

다음 페이지:

**[[Runtime API|Runtime-API-ko]]**

관련 페이지:

- [[Node|Nodes-ko]]
- [[Map|Maps-ko]]
- [[Sprite 및 Animation|Sprites-and-Animation-ko]]