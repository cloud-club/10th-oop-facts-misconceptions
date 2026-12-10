# 7장. 함께 모으기 - week 7

7장은 지금까지 얻은 개념을 모아서 구현하는 장이다.

- **개념 관점 (Conceptual Perspective)** - Domain
    - 실제 도메인의 규칙과 제약을 최대한 유사하게 반영하는 것
- **명세 관점 (Specification Perspective)** - What
    - 소프트웨어 안에서 살아 숨쉬는 객체들의 책임에 초점을 맞춤 (인터페이스)
    - 구현이 아니라 인터페이스에 대해 프로그래밍 하라[GoF 1994]
- **구현 관점 (Implementation Perspective)** - How
    - 객체들이 책임을 수행하는 데 필요한 동작하는 코드를 작성하는 것

> 인터페이스와 구현을 분리하는 것은 훌륭한 객체지향의 설계를 낳는 가장 기본적인 원칙
> 

---

## 커피 전문점

- 객체들로 구성된 커피 전문점 세상

<img width="400" alt="image" src="https://github.com/user-attachments/assets/ef775e13-3055-4873-bda4-4b0f049dd763" />

- 커피 전문점 도메인 모델

<img width="416" height="312" alt="image" src="https://github.com/user-attachments/assets/1debacdb-86a3-40ae-9112-a981832125ca" />

메뉴 항목은 메뉴판의 포함 관계

- 커피 전문점 커뮤니케이션 다이어그램

<img width="400" alt="image" src="https://github.com/user-attachments/assets/317799b8-d3ad-4545-8ef4-82409471c675" />

- 각 객체들의 인터페이스

<img width="316" height="526" alt="image" src="https://github.com/user-attachments/assets/f269bc58-6eaa-46ae-b5da-ae8728288015" />

**현실 세계 → 도메인 모델 → 협력 설계 → 공용 인터페이스 정리 → 구현**

- 커피 주문점 인터페이스

```java
interface CoffeeOrder { // 커피 주문자 -> 손님, 사장님
    void order(String menuName, Menu menu, Barista barista);
}

interface MenuItemDetails { // 메뉴 항목 -> 커피 종류, 원두 종류
    String getName();
    int cost();
}

interface MenuLookup { // 메뉴판 -> 이름에 해당하는 커피를 찾아 돌려줌
    MenuItem choose(String name);
}

interface CoffeeMaker { // 커피 제작자 -> 바리스타, 커피머신
    Coffee makeCoffee(MenuItem menuItem);
}
```

주문하라 → `CoffeeOrder` → 손님, 사장님, 친구

메뉴 항목을 찾아라 → `MenuLookup` → `MenuItemDetails` → 커피 종류, 원두 종류

제조하라 → `CoffeeMaker` → 바리스타, 커피머신

> 인터페이스와 구현을 분리하라
> 

**인터페이스(명세)**를 잘해놓으면 **구현(기능)**이 바뀌더라도 **구조(기초)**가 튼튼하기 때문에 시스템이 흔들리지 않는다. 

- 구현한 코드 (`CoffeeShop.java`)

```java
import java.util.List;

// 손님
class Customer {
    public void order(String menuName, Menu menu, Barista barista) { // 구현 중 추가
        MenuItem menuItem = menu.choose(menuName);
        Coffee cofee = barista.makeCoffee(menuItem);
        ...
    }
}

// 메뉴판
class Menu {
    private List<MenuItem> items;

    public Menu(List<MenuItem> items) {
        this.items = items;
    }

    public MenuItem choose(String name) {
        for(MenuItem each : items) {
            if (each.getName().equals(name)) {
                return each;
            }
        }
        return null;
    }
}

// 바리스타
class Barista {
    public Coffee makeCoffee(MenuItem menuItem) {
        Coffee coffee = new Coffee(menuItem);
        return coffee;
    }
}

// 커피
class Coffee {
    private String name;
    private int price;

    public Coffee(MenuItem menuItem) {
        this.name = menuItem.getName();
        this.price = menuItem.cost();
    }
}

// 메뉴 종류
public class MenuItem {
    private String name;
    private int price;

    public MenuItem(String name, int price) {
        this.name = name;
        this.price = price;
    }

    public int cost() { // 구현 중 추가
        return price;
    }

    public String getName() { // 구현 중 추가
        return name;
    }
}
```

> 객체지향 세계에서는 모든 객체가 능동적이고 자율적인 존재이다.
> 

코드로 보니까 확실히 이해하게 됐다. 현실에서의 메뉴판은 사람이 보기만 하는 수동적인 존재지만, 객체지향 세계에서의 메뉴판은 메뉴 항목들을 보여준다. 사람이 메뉴를 보자고 요청이 들어오면 그때 메뉴 항목을 보여주고, 품절된 메뉴 항목을 보여주지 않거나 신메뉴를 추가하여 보여주듯이 객체지향 세계에서의 메뉴판은 능동적이고 자율적인 존재이다.

- 커피 전문점 클래스 다이어그램

<img width="600" alt="image" src="https://github.com/user-attachments/assets/4af2534f-d32b-470b-8b19-75d3eba4b7d4" />

### 설계

> 중요한 것은 설계가 아니라 코드다. 따라서 협력을 구상하는 단계에 너무 오랜 시간을 쏟지 말고 최대한 빨리 코드를 구현해서 설계에 이상이 없는지, 설계가 구현 가능한지를 판단해야 한다.
> 

> 설계를 간단히 끝내고 최대한 빨리 구현에 돌입하라. - TDD
> 

윗 문장에서는 설계보단 구현을 더 중요시 한다는 느낌이 든다. 하지만 현 시대에는 AI가 구현을 다해준다. 그럼에도 설계보다 구현이 더 중요하나? 개발자들은 무엇을 더 중요시하고 앞으로 어떻게 해야하나?

내 생각은 도메인에 맞게 설계하고, 코드가 도메인 요구사항과 일치하는지 검토하는 것이 더 중요해진 것 같다. 현실 세상에 있는 것은 사람이고 현실 상황을 완벽히 이해할 수 있는 것은 사람이라고 생각한다. AI에게 상황을 전달한다고 해도 완벽히 전달할 수는 없다고 생각한다. 그렇기에 현실과 디지털 세상을 최대한 맞춰가는 것이 현 시점에서 사람의 역할인 것 같다. (AGI가 나오면 또 바뀌겠지만..)

도메인 모델을 얼마나 완벽히 만드느냐 (디지털 세상에 현실을 얼마나 완벽히 반영하나) → 도메인 구조 정리 능력?

---

## 코드는 세 가지 관점을 모두 제공해야 한다

개념 관점 → 클래스, 도메인을 구성하는 중요한 개념과 관계를 반영

명세 관점 → 인터페이스, 구현과 관련된 세부 사항이 드러나지 않게 하여 최대한 변화에 안정적이어야 한다

구현 관점 → 내부 구현, 메서드와 속성이 철저하게 클래스 내부로 캡슐화되어야 한다

### 인터페이스와 구현을 분리하라

명세 관점 (안정적) / 구현 관점(불안정적)

인터페이스가 구현 세부 사항을 노출하기 시작하면 아주 작은 변동에도 전체 협력이 요동치는 취약한 설계를 얻을 수밖에 없다. → 의존성 문제

- 현 시대에는 명세와 구현이 더 뚜렷하게 분리된 것 같다. 아무래도 AI 때문. 사람은 목표와 뱡항을 명세해주어 AI에게 전달하고, AI는 사람이 정해준 명세에 맞게 구현한다. 구현이 쉬워진 시대에서 목표와 방향을 정하는 사람의 역량이 더 중요해진 것 같다.
