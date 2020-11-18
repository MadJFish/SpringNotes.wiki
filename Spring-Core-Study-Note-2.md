## Spring IOC Container
* Create Objects
* Write Objects Together
* Configure Objects
* Manage the Complete Life Cycle from Creation to Destruction for Objects

## Configuration Metadata
* XML Based Configuration File
* Java Annotation Based Configuration
* Java Code Based Configuration

![Spring IOC Container](https://www.tutorialspoint.com/spring/images/spring_ioc_container.jpg) <br />
| S/N | Container | Description  |
|---|---|---|
| 1 | Spring BeanFactory Container | This is the simplest container providing the basic support for DI and is defined by the org.springframework.beans.factory.BeanFactory interface. The BeanFactory and related interfaces, such as BeanFactoryAware, InitializingBean, DisposableBean, are still present in Spring for the purpose of backward compatibility with a large number of third-party frameworks that integrate with Spring. |
| 2 | Spring ApplicationContext Container | This container adds more enterprise-specific functionality such as the ability to resolve textual messages from a properties file and the ability to publish application events to interested event listeners. This container is defined by the org.springframework.context.ApplicationContext interface. |

## Beans
**A bean is an object that is instantiated, assembled, and otherwise managed by a Spring IoC container.**
| S/N | Property | Description  |
|---|---|---|
| 1 | class | This attribute is mandatory and specifies the bean class to be used to create the bean. |
| 2 | name | This attribute specifies the bean identifier uniquely. In XMLbased configuration metadata, you use the id and/or name attributes to specify the bean identifier(s). |
| 3 | scope | This attribute specifies the scope of the objects created from a particular bean definition. |
| 4 | constructor-arg | This is used to inject the dependencies. |
| 5 | properties | This is used to inject the dependencies. |
| 6 | autowiring mode | This is used to inject the dependencies. |
| 7 | lazy-initialization mode | A lazy-initialized bean tells the IoC container to create a bean instance when it is first requested, rather than at the startup. |
| 8 | initialization method | A callback to be called just after all necessary properties on the bean have been set by the container. |
| 9 | destruction method | A callback to be used when the container containing the bean is destroyed. |

## Spring Bean Scope
| S/N | Scope | Description |
|---|---|---|
| 1 | singleton | This scopes the bean definition to a single instance per Spring IoC container (default). |
| 2 | prototype | This scopes a single bean definition to have any number of object instances. |
| 3 | request | This scopes a bean definition to an HTTP request. Only valid in the context of a web-aware Spring ApplicationContext. |
| 4 | session | This scopes a bean definition to an HTTP session. Only valid in the context of a web-aware Spring ApplicationContext. |
| 5 | global-session | This scopes a bean definition to a global HTTP session. Only valid in the context of a web-aware Spring ApplicationContext. |
| 6 | application | The application scope creates the bean instance for the lifecycle of a ServletContext. |
| 7 | websocket | WebSocket-scoped beans when first accessed are stored in the WebSocket session attributes. | <br />

## Spring Bean Life Cycle
**Rule**: Prototype scope is used for state-full bean and the singleton scope is used for stateless bean <br />
**init-method / implements InitializingBean**: specifies a method that is to be called on the bean immediately upon instantiation <br />
**destroy-method / implements DisposableBean**: specifies a method that is called just before a bean is removed from the container <br />
**default-init-method**: specifies a method that is to be called on every bean immediately upon instantiation <br />
**default-destroy-method**: specifies a method that is called just before every bean is removed from the container <br />

## Spring Bean Post Processors
Implement after the Spring container finishes instantiating, configuring and initializing a bean by plugging in one or more BeanPostProcessor implementations:
* Own Instantiation Logic
* Dependency Resolution Logic
* Custom Logic
<br />
An ApplicationContext automatically detects any beans that are defined with the implementation of the BeanPostProcessor interface and registers these beans as postprocessors, to be then called appropriately by the container upon bean creation. <br />
You can configure multiple BeanPostProcessor interfaces and you can control the order in which these BeanPostProcessor interfaces execute by setting the order property provided the BeanPostProcessor implements the Ordered interface.

## Spring Bean Definition Inheritance
Bean definition can contains configuration information:
* Constructor Arguments
* Property Values
* Container Specific Information
* Initialization Method
* Static Factory Method Name
<br />
A child bean definition inherits configuration data from a parent definition. The child definition can override some values, or add others, as needed.<br />
When you use XML-based configuration metadata, you indicate a child bean definition by using the parent attribute, specifying the parent bean as the value of this attribute.

## Spring Bean Definition Template
You can create a Bean definition template, which can be used by other child bean definitions without putting much effort. While defining a Bean Definition Template, you should not specify the class attribute and should specify abstract attribute and should specify the abstract attribute with a value of true.