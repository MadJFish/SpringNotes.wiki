## Spring Dependency Injection
| S/N | Dependency Injection Type | Description |
|---|---|---|
| 1 | Constructor-based Dependency Injection | Constructor-based DI is accomplished when the container invokes a class constructor with a number of arguments, each representing a dependency on the other class. |
| 2 | Setter-based Dependency Injection | Setter-based DI is accomplished by the container calling setter methods on your beans after invoking a no-argument constructor or no-argument static factory method to instantiate your bean. |

##
**Good Rule of Thumb**: Use constructor arguments for mandatory dependencies and setters for optional dependencies.

## Injecting Inner Bean
A `<bean/>` element inside the `<property/>` or `<constructor-arg/>` elements is called inner bean and it is shown below:
> `<?xml version = "1.0" encoding = "UTF-8"?>`
> `<beans xmlns = "http://www.springframework.org/schema/beans"`
>    `xmlns:xsi = "http://www.w3.org/2001/XMLSchema-instance"`
>    `xsi:schemaLocation = "http://www.springframework.org/schema/beans`
>    `http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">`
>    `<bean id = "outerBean" class = "...">`
>       `<property name = "target">`
>          `<bean id = "innerBean" class = "..."/>`
>       `</property>`
>    `</bean>`
> `</beans>`