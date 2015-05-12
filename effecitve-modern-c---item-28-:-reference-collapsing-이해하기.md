# reference collapsing 이해하기

item 23 에서 template parameter로 들어오는 타입이 lvalue인가, rvalue인가에 따라서 어떻게 템플릿 타입이 추론되는 지를 이야기 했다. 하지만 정확히 어떻게 universial reference가 초기화되는지는 이야기 하지 못했다. 이번 장에서 다루는 reference collapsing을 이해하면 universial reference의 초기화 방식에 대해서 정확히 알 수 있을 것이다. 

### template 타입 추론에서 reference collapsing

```c++
template<typename T>
void func(T&& param);
```

템플릿 인자 T의 타입 추론은 들어온 인자 param이 lvalue인지 rvalue인지에 따라서 결정된다. 
이때 사용되는 결정방법은 매우 간단하다. 
lvalue가 인자로 들어오면 T는 T&로 추론되고, rvalue가 인자로 들어오면 T는 참조 없이 그냥 T로 추론된다. 
예제를 보면서 더 쉽게 이해해보자.

```c++
Widget widgetFactory();

Widget w;

func(w); //w는 lvalue이므로 T는 Widget&로 추론

func(widgetFactory()); // widgetFactory의 리턴값은 rvalue이므로 T는 Widget으로 추론
```

이 추론 규칙이 universial reference와 std::forward의 토대가 된다. 앞으로 이야기 할 것이므로 잘 기억해두고 지나가자
그 이야기를 하기전에 미리 이해해야하는 부분이 있다. 그 시작은 이러하다. **C++에서 참조에대한 참조는 허용되지 않는다.**

```c++
int x;
...
auto& & rx = x; //error! 참조에 대한 참조를 선언할 수 없다.
```

이렇게 보면 이상한 부분이 떠오르지 않은가? universial reference를 사용하던 숫한 함수들과 맨처음 말했던 T의 추론규칙을 생각해보라. lvalue가 T의 인자로 오게되면 추론을 통해서 T&로 추론된다고 하였다. 그러면 위의 예제에서 보았던 func이 universial reference를 사용하는 템플릿 함수라고 가정하면 이런 이상한 인스턴싱이 발생한다.

```c++
template<typename T>
void func(T&& param);

func(w); //인스턴싱 되면 아래의 함수로

void func(Widget& && param);  //참조에 대한 참조??
```

하지만 컴파일러는 에러를 내뱉지 않는다. item 24에서 봤던 내용을 생각해보면, lvalue로 초기화된 universial reference는 lvalue reference가 된다. 그러면 어떻게 컴파일러는 위의 함수 인스턴스를 아래의 함수의 형태로 변경하는 것인가?

```c++ 
void func(Widget& param)
```

그 답이 바로 reference collapsing이다. 컴파일러가 참조에 대한 참조를 금지한다고 이야기 했지만, template 인스턴싱과 같은 특정한 상황에서 컴파일러는 그것을 금지하는 대신 reference collapsing이라는 추가 작업을 수행한다.

reference의 종류는 2가지 (lvalue, rvalue) 이다. 따라서 가능한 참조에 대한 참조의 조합은 총 4가지 경우가 있다. 그 모든 경우에 대해서 컴파일러는 다음의 룰에 따라서 reference collapsing을 진행한다.

```c++
TYPE referenceCollapsing(TYPE A, TYPE B){
    if( A == LVALUE_REF || B == LVALUE_REF )
        return LVALUE_REF;
    else 
        return RVALUE_REF;
}
```

이 룰에 따라서 위의 예제 ```void func(Widget& && param)```에서 발생한 reference collapsing을 생각해보자. lvalue reference 와 rvalue reference가 만나서 lvalue reference가 된다. 따라서 ```void func(Widget& param)```이라는 인스턴싱을 하게 된 것이다. 