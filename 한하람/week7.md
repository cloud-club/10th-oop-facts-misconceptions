# 7장. 함께 모으기

## 1. 세 가지 관점 (마틴 파울러, UML Distilled)

![세 가지 관점](image/ch7-three-perspectives.png)

| 관점 | 무엇을 보나 | 초점 | 클래스에서 드러나는 곳 |
| --- | --- | --- | --- |
| **개념 관점** | 도메인 안의 개념과 개념 사이의 관계 | 실제 도메인의 규칙과 제약을 최대한 비슷하게 반영 | 클래스 **이름** (Customer, Barista…) |
| **명세 관점** | 소프트웨어 안 객체들의 책임 = 인터페이스 | 객체가 협력을 위해 **'무엇'** 을 할 수 있나 | **public 메서드** (공용 인터페이스) |
| **구현 관점** | 실제 코드 | 책임을 **'어떻게'** 수행하나 | **속성 + 메서드 몸체** |

---

## 2. 커피 전문점 도메인

![커피 전문점 도메인](image/ch7-coffee-domain.png)

손님이 메뉴판을 보고 바리스타에게 커피를 주문하면, 바리스타가 커피를 만든다.

- 객체: 손님, 메뉴판, 메뉴 항목(4개), 바리스타, 커피
- 타입으로 묶기: 동일하게 행동하는 객체는 같은 타입으로 분류 → 손님 / 메뉴판 / 메뉴 항목 / 바리스타 / 커피 타입

```mermaid
flowchart LR
    Menu["메뉴판"] -->|"포함(합성) 1:4"| Item["메뉴 항목"]
    Menu --- Customer["손님"]
    Customer --- Barista["바리스타"]
    Barista --- Coffee["커피"]
```

- **포함(합성)**: 메뉴 항목은 메뉴판의 일부 (◆)
- **연관**: 손님은 메뉴판을 알아야 하지만 메뉴판의 일부는 아님 (선)
- 이렇게 도메인을 단순화해 표현한 것 = **도메인 모델**

---

## 3. 협력 설계하기: 메시지가 객체를 선택한다

![커피 주문 협력](image/ch7-collaboration.png)

훌륭한 객체는 훌륭한 협력을 설계할 때만 얻을 수 있다. 메시지를 먼저 정하고, 그 메시지를 받기에 적절한 객체를 고른다. 이때 **도메인 모델의 타입** 을 참고한다.

```mermaid
flowchart LR
    S(( )) -->|"커피를 주문하라(메뉴 이름)"| C["손님"]
    C -->|"메뉴 항목을 찾아라(메뉴 이름)<br/>→ 메뉴 항목 반환"| M["메뉴판"]
    C -->|"커피를 제조하라(메뉴 항목)<br/>→ 커피 반환"| B["바리스타"]
    B -->|생성하라| K["커피"]
```

1. **커피를 주문하라** → 주문 책임은 당연히 손님
2. 손님은 메뉴 항목을 모름 → **메뉴 항목을 찾아라** → 메뉴 항목을 포함하는 메뉴판
3. **커피를 제조하라** → 커피 만드는 법을 아는 바리스타
4. 바리스타가 커피를 **생성** 하면 협력 끝

---

## 4. 인터페이스 정리 → 구현

### 4-1. 인터페이스

객체가 받는 메시지 = 객체의 인터페이스 = public 오퍼레이션

```java
class Customer { public void order(String menuName) {} }
class Menu     { public MenuItem choose(String name) {} }
class Barista  { public Coffee makeCoffee(MenuItem menuItem) {} }
class Coffee   { public Coffee(MenuItem menuItem) {} }
```

### 4-2. 구현

Customer가 Menu와 Barista에 메시지를 보내려면 **참조** 가 필요 → order()의 인자로 받도록 결정. 그 결과 **구현 도중 인터페이스가 바뀌었다.**

```java
class Customer {
    public void order(String menuName, Menu menu, Barista barista) {
        MenuItem menuItem = menu.choose(menuName);
        Coffee coffee = barista.makeCoffee(menuItem);
    }
}

class Menu {
    private List<MenuItem> items;          // 내부 구현 → 캡슐화
    public MenuItem choose(String name) {
        for (MenuItem each : items)
            if (each.getName().equals(name)) return each;
        return null;
    }
}

class Barista {
    public Coffee makeCoffee(MenuItem menuItem) {
        return new Coffee(menuItem);
    }
}

class Coffee {
    private String name;
    private int price;
    public Coffee(MenuItem menuItem) {
        this.name = menuItem.getName();
        this.price = menuItem.cost();
    }
}
```

- 속성(`items`, `name`, `price`)은 책임을 정한 **뒤** 에 결정한다. 인터페이스 단계에서 객체가 어떤 속성/자료구조를 가질지 고민하지 않는다.
- MenuItem의 `getName()`, `cost()`는 **구현하다가** 발견됐다. 인터페이스는 실제로 상호작용해 봐야 정확히 보인다.

---

## 5. 코드와 세 가지 관점

같은 코드가 세 관점을 모두 보여 줘야 한다.

| 관점 | 커피 코드에서 | 왜 중요한가 |
| --- | --- | --- |
| 개념 | Customer, Menu, MenuItem, Barista, Coffee 클래스 | 소프트웨어 클래스와 도메인 개념의 간격이 좁을수록 변경할 곳을 찾기 쉽다 (커피 제조 바꾸려면 → Barista) |
| 명세 | public 메서드 | 수정하면 협력하는 모든 객체에 영향. 구현 세부를 드러내지 않는 **안정적인 인터페이스** 가 설계 실력의 척도 |
| 구현 | 속성, 메서드 몸체 | 클래스 내부의 비밀. 바뀌어도 외부에 영향이 가면 안 된다 → 철저히 캡슐화 |

### 도메인 개념을 참조하는 이유

메시지를 받을 객체를 고를 때 첫 전략은 **도메인 개념 중 가장 적절한 것** 을 고르는 것. 코드 구조와 의미를 쉽게 유추할 수 있어서 유지보수성이 좋아진다. 소프트웨어는 항상 변하고, 설계는 변경을 위해 존재한다.

### 인터페이스와 구현을 분리하라

- 명세 관점 = 클래스의 **안정적인** 측면, 구현 관점 = **불안정한** 측면
- 인터페이스가 구현 세부를 노출하면 작은 변경에도 협력 전체가 흔들린다.
- 프로그래머는 코드(구현 관점)를 가장 많이 보지만, 설계 품질을 정하는 건 **명세 관점** 이다.

---

## 6. 확장: 커피에 옵션 추가하기 (데코레이터 패턴)

> 데코레이터 패턴: "객체에 추가 요소를 동적으로 더할 수 있다." 서브클래스를 만드는 것보다 유연하게 기능을 확장한다.

요구사항: 손님이 **샷 추가, 휘핑** 같은 옵션을 붙여 주문할 수 있어야 한다.
옵션 조합마다 클래스를 만들거나(`AmericanoWithShotAndWhip`…), Coffee에 `if (hasShot())`를 쌓는 대신, **같은 타입(Coffee)으로 감싼다.**

![데코레이터 클래스 다이어그램](image/ch7-decorator-class-diagram.png)

```java
// 명세: 손님과 바리스타가 아는 건 이 인터페이스뿐
interface Coffee {
    String getName();
    int cost();
}

// 구현 1: 기본 커피 (기존 Coffee 역할)
class BasicCoffee implements Coffee {
    private final String name;
    private final int price;
    BasicCoffee(MenuItem menuItem) {
        this.name = menuItem.getName();
        this.price = menuItem.cost();
    }
    public String getName() { return name; }
    public int cost() { return price; }
}

// 구현 2: 옵션 = 커피를 감싼 커피
abstract class OptionDecorator implements Coffee {
    protected final Coffee coffee;
    OptionDecorator(Coffee coffee) { this.coffee = coffee; }
}

class Shot extends OptionDecorator {
    Shot(Coffee coffee) { super(coffee); }
    public String getName() { return coffee.getName() + ", 샷 추가"; }
    public int cost() { return coffee.cost() + 500; }
}

class Whip extends OptionDecorator {
    Whip(Coffee coffee) { super(coffee); }
    public String getName() { return coffee.getName() + ", 휘핑"; }
    public int cost() { return coffee.cost() + 300; }
}
```

```java
// 사용: 아메리카노 + 샷 2번 + 휘핑
Coffee coffee = new BasicCoffee(menu.choose("아메리카노"));
coffee = new Shot(coffee);
coffee = new Shot(coffee);   // 같은 옵션 중첩도 OK
coffee = new Whip(coffee);

System.out.println(coffee.getName() + " " + coffee.cost() + "원");
// 아메리카노, 샷 추가, 샷 추가, 휘핑 2800원
```

```mermaid
flowchart LR
    W["Whip<br/>+300"] --> S2["Shot<br/>+500"] --> S1["Shot<br/>+500"] --> B["BasicCoffee<br/>아메리카노 1500"]
```

`cost()`를 부르면 바깥 껍질부터 안쪽으로 위임하고, 돌아오면서 가격을 더한다.

![데코레이터 위임 흐름](image/ch7-decorator.png)
