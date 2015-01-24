For the dependency injection of Force & ForceMVC we are using [wired](https://github.com/ForceUniverse/wired)!

The following components in ForceMVC are di components.

* SecurityContextHolder
* HandlerExceptionResolver
* LocaleResolver 
* ServingAssistent

It is possible to override these components with your own implementation and register them as follow:

```dart
@Config
class OwnConfig {
  
  @Bean
  LocaleResolver localeResolver() {
     return new FixedLocaleResolver(Locale.ITALY);
  }
  
}
```