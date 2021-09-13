[JitpackBadge]: https://jitpack.io/v/U61vashka/MC-Auth-with-VK.svg
[Jitpack]: https://jitpack.io/#U61vashka/MC-Auth-with-VK

> [![JitpackBadge]][Jitpack]

## Project setup
  Прежде чем использовать MC-Auth-With-VK, вам нужно импортировать её в свой проект
  ### Maven
  Чтобы импортировать добавьте это в ваш pom.xml или Gradle.build <br/>
  Замените {Версия} на нынешнюю версию
```xml
        <repositories>
		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>
	</repositories>
        <dependencies>
	  <dependency>
	      <groupId>com.github.U61vashka</groupId>
	      <artifactId>MC-Auth-with-VK</artifactId>
	      <version>{Версия}</version>
	  </dependency>
        </dependencies>
```

  ### Gradle

```gradle
        repositories {
		maven { url 'https://jitpack.io' }
	}
         
        dependencies {
	        implementation 'com.github.U61vashka:MC-Auth-with-VK:{Версия}'
	}
```
  ### Depending in plugin.yml/bungee.yml
**Следующий шаг добавить в plugin.yml/bungee.yml MC-Auth-with-VK как depend или же softdepend <br/>**

**Пример SoftDepend**:
```yaml
name: ExamplePlugin
version: 1.0
author: author
main: your.main.path.here
depends: [MC-Auth-with-VK] # Используйте это если ваш плагин использует MC-Auth-with-VK, но может работать без него
```
**Пример Depend**:
```yaml
name: ExamplePlugin
version: 1.0
author: author
main: your.main.path.here
softDepends: [MC-Auth-with-VK] # Используйте это если ваш не плагин работает без MC-Auth-with-VK
```

***

**Данная страница еще будет пополняться!**