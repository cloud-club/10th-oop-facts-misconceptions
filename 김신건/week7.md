# 7주차 - 07. 함께 모으기

> 코드와 모델을 밀접하게 연관시키는 것은 코드에 의미를 부여하고 모델을 적절하게 한다. - 에릭 에반스


마틴 파울러 - UML Distilled 2판 - 객체 지향 설계 안에 존재하는 세 가지 상호 연관된 관점
- 개념 관점 (Conceptual perspective) : 실제 도메인의 규칙과 제약을 최대한 유사하게 반영하는 것이 핵심이다.
- 명세 관점 (Specification perspective)
- 구현 관점 (Implementation perspective)


-> 동일한 클래스를 세 가지 다른 방향에서 바라보는 것을 의미한다. 클래스는 세 가지 관점이라는 안경을 통해 설계와 관련된 다양한 측면을 드러낼 수 있다.
- 클래스가 은유하는 개념은 도메인 관점을 반영한다.


## 커피 전문점 도메인

### 커피 주문

- 커피를 주문하는 과정을 객체들의 협력 관계로 구현하는 예제
![[Pasted image 20261206212617.png]]
### 커피 전문점이라는 세상

- 메뉴판은 객체다.
	- 메뉴판 안에 있는 메뉴 항목 객체들을 포함하는 객체다. 
- 손님은 객체다.
- 바리스타는 자율적으로 커피를 제조하는 객체다.
- 바리스타가 제조하는 커피 역시 객체다.

![[Pasted image 20261206212745.png]]


이제 객체들 간의 관계를 보자.

- 손님 타입 / 메뉴판 타입 / 메뉴 항목 타입 / 바리스타 타입 / 커피 타입

![[Pasted image 20261206213129.png]]

![[Pasted image 20261206213046.png]]
-> (생각) 포함 / 합성 관계 표현을 자연스럽게 예시로 드네

![[Pasted image 20261206213114.png]]

-> 이제 커피 전문 점이라는 도메인 단순화해서 이해했으니 소프트웨어로 옮겨보자.
![[Pasted image 20261206213215.png]]

## 설계하고 구현하기

### 커피를 주문하기 위한 협력 찾기

- (리마인드 문구) 객체지향의 첫 번째 목표는 훌륭한 객체를 설계하는 것이 아니라 훌륭한 협력을 설계하는 것이라는 점을 잊지말자. 훌륭한 객체는 훌륭한 협력을 설계할 때만 얻을 수 있다.

![[Pasted image 20261206213353.png|256]]

메세지는 찾았고. 이 메세지를 처리하려면? 객체를 선택하자. -> 어디서? 도메인 모델이라는 재료 안에서 찾아보자.

![[Pasted image 20261206213452.png]]



![[Pasted image 20261206213523.png]]

이제 그러면 이건 또 누구에게 할당하는가? 메뉴 항목을 가장 잘하는 객체에게 할당하는게 가장 적절하다.

![[Pasted image 20261206213551.png]]

![[Pasted image 20261206213628.png]]

![[Pasted image 20261206213642.png]]

> [!note]
> 의사소통이라는 목적에 부합한다면 용도에 맞게 얼마든지 UML을 수정하고 뒤틀어라. UML은 의사소통을 위한 표기법이지 꼭 지켜야 하는 법칙이 아니다.

![[Pasted image 20261206213747.png]]


-> 이렇게 객체, 책임, 메시지 윤곽을 잡았다. 이제 메시지를 정제하고 인터페이스를 구현 가능할 정도로 상세하게 정제하면 된다.

### 인터페이스 정리하기

![[Pasted image 20261206213839.png]]

![[Pasted image 20261206213852.png]]


객체들의 협력 = 실행 시간 안에 컴퓨터 안에서 일어나는 상황을 동적으로 묘사한 모델이다.
실제 소프트웨어의 구현 = 동적인 객체가 아닌 정적인 타입을 이용해 이뤄진다.

=> 따라서, 객체들을 포괄하는 타입을 정의한 후 식별된 오퍼레이션을 타입의 인터페이스에 추가해야 한다.

```java
class Customer {
	public void order(String menuName) {}	
}

class MenuItem {
}

class Menu {
	public MenuItem choose(String name) {}
}

class Barista {
	public Coffee makeCoffee(MenuItem menuItem) {}
}

class Coffee {
	public Coffee(MenuItem menuItem) {}
}
```

### 구현하기

이제 오퍼레이션을 수행하는 방법을 메서드로 구현하자.

#### Customer의 협력

![[Pasted image 20261206214219.png]]

![[Pasted image 20261206214200.png]]


```java
class Customer {

	// 1. 객체에 대한 참조를 얻기 위해 인자로 전달받는 방법을 선택했다.
	// 이로써 결과적으로 인터페이스가 변경됨
	// (중요 - 생각) 인터페이스는 바뀔 수 있다. 협력을 구성하는 단계가 완벽할 수 없다. 설계가 아니라 코드가 중요하다.
	public void order(String menuName, Menu menu, Barista barista) {
		MenuItem menuItem = menu.choose(menuName);
		Coffee coffee = barista.makeCoffee(menuItem);
		// ...
	}	
	
}

class MenuItem {
}

class Menu {
	public MenuItem choose(String name) {}
}

class Barista {
	public Coffee makeCoffee(MenuItem menuItem) {}
}

class Coffee {
	public Coffee(MenuItem menuItem) {}
}
```

#### Menu 의 책임


```java
class Menu {
	private List<MenuItem> items;
	// 이걸 여기에 포함시킬것도 구현하다보니 결정된 사항이다.
	
	public Menu(List<MenuItem> items) {
		this.items = items;
	}

	public MenuItem choose(String name) {
		for(MenuItem item : items) {
			if(item.getName().equals(name)) {
				return item;
			}
		}
		
		return null;
	}
}

class Barista {
	public Coffee makeCoffee(MenuItem menuItem) {}
}

class Coffee {
	public Coffee(MenuItem menuItem) {}
}
```


#### Barista

```java
class Barista {
	public Coffee makeCoffee(MenuItem menultem) {
		Coffee coffee = new Coffee (menuItem);
		return coffee;
	}
}
```


#### Coffee

```java
class Coffee {
	private String name;
	private int price;

	public Coffee(MenuItem menuItem) {
		this.name = menuItem.getname();
		this.price = menuItem.cost();
	}
}
```

```java
class MenuItem {
	private String name;
	private int price;

	public MenuItemString name, int price) {
		this.name = name;
		this.price = price;
	}
	
	public int cost() {
		return price;
	}

	public String getName() {
		return name;
	}
}
```

![[Pasted image 20261206214949.png]]


![[Pasted image 20261206215031.png]]


## 코드와 세 가지 관점

### 코드는 세 가지 관점을 모두 제공해야 한다

- 개념 관점: 클래스들
- 명세 관점: 클래스의 인터페이스를 바라본다.
	- 객체의 인터페이스를 수정하면 해당 객체와 협력하는 모든 객체에게 영향을 미칠 수 밖에 없다.
	- 객체의 인터페이스는 수정하기 어렵다는 사실을 명심하라
- 구현 관점: 클래스의 내부 구현
	- 메서드와 속성이 철저하게 클래스 내부로 캡슐화돼야 한다는 것을 의미


> 하나의 클래스 안에 세 가지 관점을 모두 포함하면서도 각 관점에 대응되는 요소를 명화하고 깔끔하게 드러낼 수 있다.
### 도메인 개념을 참조하는 이유

- 도메인 개념 안에서 적절한 객체를 선택하는 것은 도메인에 대한 지식을 기반으로 코드의 구조와 의미를 쉽게 유추할 수 있게 한다.

![[Pasted image 20261206215342.png]]

### 인터페이스와 구현을 분리하라

- 명세 관점과 구현 관점을 분리하는 것은 중요하다.
- 명세 관점이 설계를 주도하게 되면 설계의 품질이 향상될 수 있다.

![[Pasted image 20261206215451.png]]