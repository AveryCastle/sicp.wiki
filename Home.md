# 컴퓨터 프로그램의 구조와 해석1

### 1.2.1 되돌거나recursion 반복하는 iteration 프로세스

여기에서 factorial 함수를 예로 들어 설명한다. 
factorial을 구현하는 프로시저 2가지를 제시한다.

**1. recursive process**
```{.clojure}
(defn factorial [ n ]
    (if (= n 1)
        1
        (* n (factorial (- n 1)))))
```

```{.clojure}
(factorial 6)
(* 6 (factorial 5))
(* 6 (* 5 (factorial 4)))
(* 6 (* 5 (* 4 (factorial 3))))
(* 6 (* 5 (* 4 (* 3 (factorial 2)))))
(* 6 (* 5 (* 4 (* 3 (* 2 (factorial 1))))))
(* 6 (* 5 (* 4 (* 3 (* 2 (* 1 1))))))
(* 6 (* 5 (* 4 (* 3 (* 2 1)))))
(* 6 (* 5 (* 4 (* 3 2))))
(* 6 (* 5 (* 4 6)))
(* 6 (* 5 24))
(* 6 120)
720
```

**2. iterative process**
```{.clojure}
(defn factorial[n]
   (fact-iter [1 1 n]))

(defn fact-iter[product counter max-counter]
   (if (> counter max-counter)
       product
       (fact-iter (* product counter)
           (+ counter 1)
           (max-counter))))
```

```{.clojure}
(factorial 6)
(fact-iter 1 1 6)
(fact-iter 1 2 6)
(fact-iter 2 3 6)
(fact-iter 6 4 6)
(fact-iter 24 5 6)
(fact-iter 120 6 6)
(fact-iter 720 7 6)
720
```

위 1번은 맞바꿈 계산법에 따라 식이 옆으로 펼쳐졌다가 다시 줄어드는 꼴을 볼 수 있다.
프로세스가 곧바고 연산을 하지 않고 자꾸 미루어 놓은 탓에 식이 옆으로 늘어나다가 곱셈 연산을 하면서 줄어들기 시작한다.
이처럼 곧바로 셈하지 못하고 미루어 놓은 연산이 끈처럼 이어지는게 **recursive process**의 특징이다.
recursive process는 프로세스 안에 상태변수가 없고, '어디까지 계산했는지' 알아내려면 별도의 숨은 정보가 더 있어야 한다.

2번 프로세스는 계산 꼴이 늘어나거나 줄어들지 않는다, n의 크기와 상관없이 product, counter, max-count 변수에 단계마다 구한 값만 넣어주면 그만이다. 이것을 **iterative process**라고 한다. iterative process는 보통 상태변수(state variable)이 있어서 반복할 때마다 바뀌는 계산 상태를 간추려서 기록해 둘 수 있고, 계산 단계가 넘어갈 때마다 상태변수 값을 고쳐 쓰는 규칙이 있으며, (때에 따라) 계산을 끝낼 조건을 따지는 마무리 검사 과정이 있다. 2번 프로시저에서는 product가 state variable이다. iterative process는 프로세스 단계마다 변수에 상태값을 저장하기 때문에 잠시 멈추더라도 세 변수만 알면 실행기가 곧바로 계산을 이어갈 수 있다. 

#### recursive process vs recursive procedure
recursive procedure는 프로시저를 정의하는 글(식) 속에서 자신을 불러 쓴다. 자기 자신을 호출하는 식이 있다.
recursive process는 실제 계산이 자기 자신을 호출하는 꼴로 펼쳐진다는 뜻이다.
보통 널리 쓰이는 언어(C, Java 같이) 번역기(compiler 또는 실행기) 내부에서 recursive procedure를 해석할 때, 그 process가 반복하는 것인지 따져보지 않고, 프로시저를 불러 쓰는 횟사우 비례하는 만큼 기억 공간을 쓰도록, 곧 되도는 프로세스만 내놓게끔 처리하여 procedure와 process를 헷갈려 한다.

#### tail recursive
반복하는 프로세스(그 프로세스의 프로시져가 recursive procedure라고 해도)를 정해진 기억 공간만 써서 돌아가게 하는 것을 말한다.

네네 대답만 하지 말고 실천을 하자.
세미나를 들었으면 거기서 내용을 기억하고 실천을 해라. 아샬님 왈
하나라도 건져서 그거를 무조건 실천한다.
실천이 중요하다. 하는게!(강조)
무조건 하는 겁니다.