## Constant를 사용하여 숫자를 표현

하드 코딩된 숫자를 사용하면 코드 가독성이 떨어지고 유지보수가 어려워진다. 매직 넘버 사용으로 인해 값의 목적을 이해하기 어려워지고 값을 변경하거나 재사용이 필요한 경우 잠재적인 버그를 유발할 수 있다. Constant로 의미 있는 이름을 제공하고 코드 가독성을 향상시킵니다.

하위처럼 코드에서 직접적으로 숫자를 사용하는 대신 Constant를 사용함으로 코드 가독성을 개선 한다.
```
// Bad example: Magic number used directly in the code
if (score >= 70) {
    System.out.println("Pass");
}
```

```
// Good example: Constants used for better readability
final int PASS_THRESHOLD = 70;
if (score >= PASS_THRESHOLD) {
    System.out.println("Pass");
}
```

## 깊은 중첩을 피하고 초기 반환을 사용

깊게 중첩된 코드는 가독성을 떨어뜨리고 로직을 이해하기 어렵게 만든다. 깊은 중첩은 논리를 추론하고 모든 경우가 올바르게 처리되었는지 확인하기가 더 어려워져 버그를 유발할 수 있다.  또한 깊은 중첩은 코드 리뷰가 어렵고 향후 코드 변경을 오류 발생 가능성이 높은 상태로 만들 수 있다.
초기 반환은 코드의 가독성을 개선하고 유지 보수가 쉬워진다.

if의 깊은 중첩문 대신 초기 반환을 사용하는 예제 코드이다.

```
// Bad example: Deeply nested if-else blocks
public void processOrder(Order order) {
    if (order != null) {
        if (order.isComplete()) {
            if (order.isPaid()) {
                // Process the order
            } else {
                // Handle payment processing
            }
        } else {
            // Handle incomplete order
        }
    }
}
```

```
// Good example: Use early returns to flatten the code
public void processOrder(Order order) {
    if (order == null) {
        return;
    }

    if (!order.isComplete()) {
        // Handle incomplete order
        return;
    }

    if (!order.isPaid()) {
        // Handle payment processing
        return;
    }

    // Process the order
}
```

Reference

[Java: Best Practices for Writing Clean and Professional Code](https://medium.com/javarevisited/java-best-practices-for-writing-clean-and-professional-code-6b575ce224f)