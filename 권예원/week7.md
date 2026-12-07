# 7장. 함께 모으기

## 객체지향 설계 안의 세 가지 관점

마틴 파울러(Martin Fowler)가 제시한 객체지향 설계의 세 가지 관점

- **개념 관점 conceptual perspective**
  - 도메인 안에 존재하는 개념과 개념 사이의 관계를 표현
  - 소프트웨어와 무관하게, 사용자가 도메인을 바라보는 관점을 반영
- **명세 관점 specification perspective**
  - 소프트웨어 안에서 동작하는 객체들의 책임에 초점
  - 객체가 협력을 위해 **무엇**을 할 수 있는가 → 객체의 **인터페이스**
- **구현 관점 implementation perspective**
  - 객체들이 책임을 수행하는 데 필요한 동작하는 코드를 작성
  - 객체의 책임을 **어떻게** 수행할 것인가 → 속성과 메서드의 구현

> 👀 세 관점은 순서대로 진행되는 단계가 아니라<br>
> 동일한 클래스를 서로 다른 방향에서 바라보는 것
>
> 클래스는 세 관점을 모두 수용하되, 각 관점의 경계가 명확하게 드러나야 한다

---

## 커피 전문점 도메인

### 커피 주문

<mark>손님이 메뉴판을 보고 커피를 선택해 바리스타에게 주문 → 바리스타가 커피를 제조해 손님에게 건넴</mark>

<mark>메뉴판 : 아메리카노, 카푸치노, 카라멜 마키아또, 에스프레소</mark>

### 커피 전문점이라는 세상

객체지향 관점에서 커피 전문점 = 객체들로 구성된 작은 세상

- <mark>손님 객체 : 커피를 주문한다</mark>
- <mark>메뉴판 객체 : 네 개의 메뉴 항목 객체를 포함한다</mark>
- <mark>바리스타 객체 : 커피를 제조한다</mark>
- <mark>커피 객체 : 바리스타가 제조한 결과물</mark>

객체들 간의 관계

- <mark>손님은 메뉴판에서 메뉴 항목을 선택할 수 있어야 한다 → 손님과 메뉴판 사이의 관계</mark>
- <mark>손님은 바리스타에게 주문을 해야 한다 → 손님과 바리스타 사이의 관계</mark>
- <mark>바리스타는 커피를 제조한다 → 바리스타와 커피 사이의 관계</mark>

동적인 객체를 정적인 타입으로 추상화 → 복잡성 낮추기

- <mark>손님 타입, 메뉴판 타입, 메뉴 항목 타입, 바리스타 타입, 커피 타입</mark>
- <mark>메뉴판 타입과 메뉴 항목 타입 → 포함 containment / 합성 composition 관계</mark>
- <mark>손님 타입과 메뉴판 타입 → 연관 association 관계</mark>

```mermaid
classDiagram
    direction LR
    class Customer["손님"]
    class Menu["메뉴판"]
    class MenuItem["메뉴 항목"]
    class Barista["바리스타"]
    class Coffee["커피"]
    Customer --> Menu
    Customer --> Barista
    Menu *-- "4" MenuItem
    Barista ..> Coffee : 제조
```

> 👀 **도메인 모델 domain model**<br>
> : 소프트웨어가 대상으로 하는 영역인 도메인을 단순화해서 표현한 모델
>
> 도메인 모델은 개념 관점에서 바라본 커피 전문점의 모습<br>
> 실제로 어떤 클래스가 필요한지는 협력을 설계하면서 결정된다

---

## 설계하고 구현하기

### 커피를 주문하기 위한 협력 찾기

협력을 설계할 때는 객체가 메시지를 선택하는 것이 아니라 **메시지가 객체를 선택**하게 해야 한다

1. <mark>'커피를 주문하라' 메시지 → 수신할 객체 : 손님</mark>
2. <mark>손님은 메뉴 항목을 모른다 → '메뉴 항목을 찾아라'(메뉴 이름) 메시지 → 수신할 객체 : 메뉴판</mark>
3. <mark>손님은 커피를 제조할 수 없다 → '커피를 제조하라'(메뉴 항목) 메시지 → 수신할 객체 : 바리스타</mark>
4. <mark>바리스타는 커피를 만든다 → '생성하라' 메시지 → 수신할 객체 : 커피</mark>

```mermaid
%%{init: {"sequence": {"mirrorActors": false}}}%%
sequenceDiagram
    participant C as 손님
    participant M as 메뉴판
    participant B as 바리스타
    participant F as 커피
    Note over C: 커피를 주문하라
    C->>M: 메뉴 항목을 찾아라(메뉴 이름)
    M-->>C: 메뉴 항목
    C->>B: 커피를 제조하라(메뉴 항목)
    B->>F: 생성하라
    F-->>B: 커피
    B-->>C: 커피
```

> 👀 도메인 모델은 협력에 참여할 객체를 찾을 때 **영감**을 주는 재료
>
> 현실 속 메뉴판은 스스로 메뉴 항목을 찾지 못하지만<br>
> 소프트웨어 속 메뉴판은 스스로 메뉴 항목을 찾는다 → 이상한 나라의 객체

### 인터페이스 정리하기

객체가 수신한 메시지 = 객체의 인터페이스

- <mark>손님 : 커피를 주문하라</mark>
- <mark>메뉴판 : 메뉴 항목을 찾아라</mark>
- <mark>바리스타 : 커피를 제조하라</mark>
- <mark>커피 : 생성하라</mark>

객체들의 협력은 실행 시간에 일어나지만, 객체의 인터페이스는 **타입**(클래스)으로 정적으로 정의한다

```py
class Customer:
    def order(self, menu_name): ...


class Menu:
    def choose(self, name): ...


class Barista:
    def make_coffee(self, menu_item): ...


class Coffee:
    def __init__(self, menu_item): ...
```

<sub>메시지가 메서드로 바뀐 상태: 명세 관점의 클래스</sub>

### 구현하기

인터페이스를 정한 뒤 각 객체가 책임을 수행하는 데 필요한 속성과 메서드 본문을 채운다

- <mark>손님은 메뉴판과 바리스타에게 메시지를 보내야 한다 → 둘에 대한 참조가 필요</mark>
- <mark>메뉴판은 메뉴 항목을 찾아야 한다 → 메뉴 항목 목록을 내부에 보관</mark>
- <mark>커피는 이름과 가격을 가진다 → 메뉴 항목에서 이름과 가격을 받아 생성</mark>

```py
class MenuItem:
    def __init__(self, name, price):
        self.name = name
        self.price = price


class Menu:
    def __init__(self, items):
        self._items = items                         # 메뉴 항목은 메뉴판 안에 감춤

    def choose(self, name):
        for item in self._items:
            if item.name == name:
                return item
        return None


class Coffee:
    def __init__(self, menu_item):
        self.name = menu_item.name
        self.price = menu_item.price


class Barista:
    def make_coffee(self, menu_item):
        return Coffee(menu_item)                    # 어떻게 만드는지는 바리스타가 결정


class Customer:
    def order(self, menu_name, menu, barista):
        menu_item = menu.choose(menu_name)          # 메뉴판에게 요청
        return barista.make_coffee(menu_item)       # 바리스타에게 요청
```

> 👀 구현 도중 인터페이스가 바뀌는 것은 자연스럽다<br>
> <mark>손님이 메뉴판과 바리스타를 알아야 한다는 사실은 구현하면서 드러남 → order()의 인자가 늘어남</mark>
>
> 설계는 코드를 작성하는 데 필요한 사고를 돕는 것일 뿐<br>
> 머릿속 설계를 빨리 코드로 옮겨 검증하는 것이 중요하다

---

## 코드와 세 가지 관점

### 코드는 세 가지 관점을 모두 제공해야 한다

- **개념 관점** : `Customer`, `Menu`, `MenuItem`, `Barista`, `Coffee` → 도메인 개념을 그대로 반영
  - <mark>커피 제조 방식이 바뀌면 Barista만, 메뉴가 바뀌면 Menu만 보면 된다</mark>
- **명세 관점** : 클래스의 공용 인터페이스 → 외부의 객체가 의존하는 부분
  - 인터페이스는 수정하기 어렵다 → 변화에 안정적인 인터페이스를 만들어야 한다
- **구현 관점** : 메서드의 본문과 속성 → 외부에 영향을 미치지 않고 바꿀 수 있어야 한다

### 도메인 개념을 참조하는 이유

- 도메인 개념 안에서 적절한 객체를 선택 → 도메인에 대한 지식을 기반으로 코드 구조와 의미를 쉽게 유추
- 도메인 개념과 코드 사이의 **표현적 차이** 감소 → 시스템의 유지보수성 ↑
- 요구사항이 바뀔 때 **어디를 고쳐야 하는지** 찾기 쉬워진다

### 인터페이스와 구현을 분리하라

> 👀 클래스를 볼 때 명세 관점과 구현 관점을 섞지 말고 구분해서 생각하라
>
> 명세 관점 : 클래스의 안정적인 측면 → 공용 인터페이스<br>
> 구현 관점 : 클래스의 불안정한 측면 → 속성과 메서드 본문
>
> 인터페이스가 구현 세부 사항을 노출하기 시작하면 아주 작은 변경에도 협력자에게 파급효과가 퍼진다

```mermaid
flowchart LR
    A["개념 관점<br>도메인 모델"] --> B["명세 관점<br>메시지 → 인터페이스"] --> C["구현 관점<br>속성과 메서드"]
```

---

## 적용

### 1. 클래스 이름은 도메인 용어에서 가져온다

> **근거:** 도메인 개념을 참조하면 표현적 차이가 줄어들고 수정할 위치를 찾기 쉬워진다(「도메인 개념을 참조하는 이유」).

- 기획서, 정책 문서, 운영팀이 쓰는 단어를 그대로 클래스와 메서드 이름에 쓴다.
- `DataManager`, `InfoHelper`처럼 도메인에 없는 이름은 무엇을 책임지는지 드러내지 못한다.

```py
# 피할 것: 도메인에 없는 이름
class OrderDataManager:
    def process(self, data): ...

# 권장: 기획서의 용어 그대로
class Menu:
    def choose(self, name): ...


class Barista:
    def make_coffee(self, menu_item): ...
```

→ "할인 정책이 바뀌었다"는 요청이 오면 `DiscountPolicy`를 열면 된다.

### 2. 메시지를 먼저 정하고, 그 메시지를 받을 객체를 고른다

> **근거:** 메시지가 객체를 선택하게 하라(「커피를 주문하기 위한 협력 찾기」).

- 기능 하나를 "누가 누구에게 무엇을 요청하는가"로 먼저 적는다.
- 각 요청을 처리할 수 있는 지식을 가진 객체에게 메시지를 맡긴다.

```txt
커피 주문 기능
손님     → 메뉴판   : 메뉴 항목을 찾아라   choose(name)
손님     → 바리스타 : 커피를 제조하라     make_coffee(menu_item)
바리스타 → 커피     : 생성하라           Coffee(menu_item)
```

→ 메시지 목록이 곧 각 클래스의 공용 인터페이스가 된다.

### 3. 공용 인터페이스에 구현 세부 사항을 노출하지 않는다

> **근거:** 명세 관점과 구현 관점을 분리해야 변경의 파급효과를 막을 수 있다(「인터페이스와 구현을 분리하라」).

- 내부 자료구조(list, dict)를 그대로 반환하거나 받지 않는다.
- 호출하는 쪽은 "메뉴 항목을 찾아 달라"고 요청만 한다.

```py
# 피할 것: 내부 list를 꺼내서 손님이 직접 찾음
class Menu:
    def __init__(self, items):
        self.items = items


item = next(i for i in menu.items if i.name == "아메리카노")

# 권장: 찾는 책임은 메뉴판에게
class Menu:
    def __init__(self, items):
        self._items = {item.name: item for item in items}   # list → dict로 바꿔도 외부는 그대로

    def choose(self, name):
        return self._items.get(name)


item = menu.choose("아메리카노")
```

→ 메뉴판 내부 구조를 list에서 dict로 바꿔도 손님 코드는 고치지 않는다.

---

## 관련 자료

### 오픈소스 코드로 보는 명세 관점과 구현 관점

| 명세 (인터페이스) | 구현 | 보면 좋은 점 |
| --- | --- | --- |
| Go [`io.Reader`](https://github.com/golang/go/blob/master/src/io/io.go) | [`strings.Reader`](https://github.com/golang/go/blob/master/src/strings/reader.go), [`bufio.Reader`](https://github.com/golang/go/blob/master/src/bufio/bufio.go), `os.File` 등 | `Read(p []byte)` 메서드 하나만 공개. 메시지 하나로 역할을 정의하는 최소 인터페이스 |
| Spring [`PlatformTransactionManager`](https://github.com/spring-projects/spring-framework/blob/main/spring-tx/src/main/java/org/springframework/transaction/PlatformTransactionManager.java) | [`DataSourceTransactionManager`](https://github.com/spring-projects/spring-framework/blob/main/spring-jdbc/src/main/java/org/springframework/jdbc/datasource/DataSourceTransactionManager.java), [`JpaTransactionManager`](https://github.com/spring-projects/spring-framework/blob/main/spring-orm/src/main/java/org/springframework/orm/jpa/JpaTransactionManager.java) | `getTransaction` / `commit` / `rollback`만 공개. JDBC에서 JPA로 바꿔도 `@Transactional` 코드는 그대로 |
| Java [`java.util.List`](https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/java/util/List.java) | `ArrayList`, `LinkedList` | 같은 메시지에 다른 내부 구조. 변수 타입은 `List`로 선언하는 관례 |
| JDBC [`java.sql.Connection`](https://github.com/openjdk/jdk/blob/master/src/java.sql/share/classes/java/sql/Connection.java) | 각 DB 벤더의 드라이버 | 명세는 JDK에, 구현은 MySQL·PostgreSQL 드라이버에. 명세와 구현이 아예 다른 프로젝트에 있음 |
| SLF4J [`Logger`](https://github.com/qos-ch/slf4j/blob/master/slf4j-api/src/main/java/org/slf4j/Logger.java) | Logback, Log4j 2 바인딩 | 애플리케이션은 API에만 의존, 구현은 실행 시점에 교체 |
| Python [`collections.abc`](https://github.com/python/cpython/blob/main/Lib/_collections_abc.py) | `list`, `dict`, 직접 만든 컬렉션 | `Sequence`, `Mapping` 같은 행동 묶음으로 타입을 정의 (3장 Protocol과 연결) |

### 함께 읽어볼 글

- Martin Fowler, [UML Distilled](https://martinfowler.com/books/uml.html): 개념/명세/구현 세 관점의 출처
- Martin Fowler, [UbiquitousLanguage](https://martinfowler.com/bliki/UbiquitousLanguage.html): 도메인 용어를 코드에 그대로 쓰는 이유 (「도메인 개념을 참조하는 이유」와 연결)
- Martin Fowler, [AnemicDomainModel](https://martinfowler.com/bliki/AnemicDomainModel.html): 도메인 객체가 데이터만 갖고 행동은 서비스에 몰리는 안티패턴 (상태보다 행동, 2장과 연결)
- Martin Fowler, [TellDontAsk](https://martinfowler.com/bliki/TellDontAsk.html): 데이터를 꺼내 묻지 말고 객체에게 시켜라 (5장 「묻지 말고 시켜라」와 연결)

## 깊게 보기: Unity EventSystem

버튼 클릭이 처리되는 과정을 [uGUI 소스](https://github.com/Unity-Technologies/uGUI)로 따라가 봤다.

<sub>uGUI 코드는 GitHub 소스에서 가져왔고, 한글 주석은 내가 붙였다.</sub>

### 명세: 메서드 하나짜리 인터페이스

[`EventInterfaces.cs`](https://github.com/Unity-Technologies/uGUI/blob/main/com.unity.ugui/Runtime/UGUI/EventSystem/EventInterfaces.cs)

```csharp
// 메서드 없음. "이벤트를 받는 쪽"이라는 표시만 한다
public interface IEventSystemHandler
{
}

// 클릭 메시지 하나만 정의한 인터페이스
// 드래그, 마우스 진입 등은 IDragHandler, IPointerEnterHandler로 따로 나뉨
public interface IPointerClickHandler : IEventSystemHandler
{
    void OnPointerClick(PointerEventData eventData);  // 클릭 위치, 버튼 종류 등이 담겨 옴
}
```

- <mark>메시지 하나당 인터페이스 하나</mark>

### 보내는 쪽: 구현을 모른다

[`ExecuteEvents.cs`](https://github.com/Unity-Technologies/uGUI/blob/main/com.unity.ugui/Runtime/UGUI/EventSystem/ExecuteEvents.cs)

```csharp
// 클릭된 오브젝트의 컴포넌트마다 호출: 이 컴포넌트에 메시지를 보낼지 판단
private static bool ShouldSendToComponent<T>(Component component) where T : IEventSystemHandler
{
    var valid = component is T;          // T(예: IPointerClickHandler)를 구현했는지만 확인
    if (!valid)                          // 클래스 이름, 상속 관계는 안 봄
        return false;

    var behaviour = component as Behaviour;
    if (behaviour != null)
        return behaviour.isActiveAndEnabled;  // 꺼진 컴포넌트는 제외
    return true;
}

// 실제로 클릭 메시지를 보내는 부분
private static void Execute(IPointerClickHandler handler, BaseEventData eventData)
{
    // handler가 Button인지 Toggle인지 모름. 메시지만 보냄
    handler.OnPointerClick(ValidateEventData<PointerEventData>(eventData));
}
```

### 받는 쪽: 같은 메시지, 다른 반응

[`Button.cs`](https://github.com/Unity-Technologies/uGUI/blob/main/com.unity.ugui/Runtime/UGUI/UI/Core/Button.cs)

```csharp
// Button은 IPointerClickHandler를 구현 → 클릭 메시지를 받을 수 있음
public class Button : Selectable, IPointerClickHandler, ISubmitHandler
{
    public virtual void OnPointerClick(PointerEventData eventData)
    {
        if (eventData.button != PointerEventData.InputButton.Left)  // 왼쪽 클릭만 처리
            return;

        Press();  // 인스펙터에 연결한 onClick 이벤트 실행
    }
}
```

직접 만든 스크립트 <sub>(실행해 보지 않은 예시)</sub>

```csharp
// 인터페이스만 구현하면 EventSystem 코드 수정 없이 클릭을 받음
public class MenuSlot : MonoBehaviour, IPointerClickHandler
{
    [SerializeField] private string menuName;  // 인스펙터에서 메뉴 이름 입력

    public void OnPointerClick(PointerEventData eventData)
    {
        Debug.Log($"{menuName} 선택");  // Button과 다른 방식으로 반응
    }
}
```

- `Toggle`도 같은 인터페이스를 구현 → 클릭하면 켜짐/꺼짐 전환

### 세 가지 관점

| 관점 | Unity 클릭 이벤트 |
| --- | --- |
| 개념 | 화면의 무언가를 누르면 그것이 반응한다 |
| 명세 | `IPointerClickHandler.OnPointerClick` |
| 구현 | `Button`: onClick 실행 / `Toggle`: 상태 전환 / `MenuSlot`: 로그 출력 |

### 커피 전문점과 비교

| 커피 전문점 | Unity |
| --- | --- |
| 손님 | `ExecuteEvents` |
| 커피를 제조하라 | `OnPointerClick` |
| 바리스타 | `Button`, `Toggle`, `MenuSlot` |

### 같은 구조의 다른 사례

- `IDamageable`: `if (hit.TryGetComponent(out IDamageable target)) target.TakeDamage(10);` → 적, 상자, 플레이어가 각자 처리
- `ISerializationCallbackReceiver`: 직렬화 전후로 `Dictionary` ↔ 리스트 두 개 변환
- `IDragHandler`, `IDropHandler`: 인벤토리 드래그 앤 드롭

> 👀 보내는 쪽은 메시지만 알고, 받는 쪽이 어떻게 처리할지는 각자 정한다
