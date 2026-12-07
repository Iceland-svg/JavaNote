
Spring Boot 自动装配的核心，是**基于“约定优于配置”原则，根据类路径下的依赖和用户的自定义配置，动态地向IoC容器注册所需Bean的机制**。它让开发者只需引入Starter依赖，应用便能自动完成大量基础配置。

### 🚪 入口：@SpringBootApplication 的三重职责

自动装配的起点是主启动类上的`@SpringBootApplication`注解，它是一个复合注解，主要包含三个核心部分：

1. **`@SpringBootConfiguration`**：标识这是一个配置类，本质上是`@Configuration`的派生。
2. **`@ComponentScan`**：负责扫描**当前包及其子包**下的`@Component`、`@Service`等注解，完成业务组件的注册。
3. **`@EnableAutoConfiguration`**：这是**自动装配的总开关**，负责触发后续的自动配置逻辑。

### ⚙️ 核心流程：@EnableAutoConfiguration 如何工作

`@EnableAutoConfiguration`的核心是通过`@Import(AutoConfigurationImportSelector.class)`将自动配置的逻辑导入进来。整个流程可以分为三个关键步骤：

**1. 加载候选配置类（SPI机制）**
Spring Boot使用`SpringFactoriesLoader`工具，扫描类路径下所有JAR包中的特定文件，读取其中声明的**自动配置类全限定名列表**，作为候选配置。这个注册文件的位置在不同版本中有变化：

- **Spring Boot 1.x ~ 2.6**：读取`META-INF/spring.factories`文件中`org.springframework.boot.autoconfigure.EnableAutoConfiguration`键下的配置类列表。
- **Spring Boot 2.7+**：引入新的文件`META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`，直接列出配置类名，同时兼容旧方式。
- **Spring Boot 3.x**：**完全移除**了对`spring.factories`中自动配置的支持，**仅支持**新的`.imports`文件。这种方式更静态、透明，加载效率更高。

**2. 条件过滤（精准装配）**
加载到的候选配置类**不会全部生效**。每个自动配置类上都标注了一系列`@Conditional`注解，Spring会逐一评估，只有**所有条件都满足**的配置类才会被保留并解析。这确保了自动配置的“智能”和“无侵入性”。

常见的条件注解包括：
- **`@ConditionalOnClass`**：类路径下**存在**指定类时生效（如存在`DataSource.class`才配置数据源）。
- **`@ConditionalOnMissingBean`**：容器中**不存在**指定Bean时才生效。这赋予了用户覆盖默认配置的最高优先级，是“约定优于配置”的关键体现。
- **`@ConditionalOnProperty`**：配置文件中某个属性存在或为特定值时生效。
- **`@ConditionalOnWebApplication`**：仅在Web应用环境中生效。

**3. 注册Bean与绑定配置**
通过条件过滤的自动配置类，本质上就是普通的`@Configuration`类。它们通过`@Bean`方法向容器注册Bean，并常结合`@EnableConfigurationProperties`和`@ConfigurationProperties`，将`application.yml`中的属性批量绑定到配置Bean上，完成最终装配。

### 💡 示例：数据源自动配置的简化逻辑

以`DataSourceAutoConfiguration`为例，其核心逻辑清晰地体现了上述流程：

```java
@AutoConfiguration // Spring Boot 3.x推荐，是@Configuration的派生
@ConditionalOnClass(DataSource.class) // 条件1：类路径存在DataSource
@EnableConfigurationProperties(DataSourceProperties.class) // 绑定配置属性
public class DataSourceAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean // 条件2：用户没有自定义DataSource Bean
    public DataSource dataSource(DataSourceProperties properties) {
        // 根据配置创建连接池（如HikariCP）
        return properties.initializeDataSourceBuilder().build();
    }
}
```
只有当项目引入了JDBC相关依赖（`DataSource`类存在），**且**开发者没有自行定义`DataSource` Bean时，这个自动配置才会生效。如果开发者定义了自己的`DataSource`，默认配置就会自动“退让”。

### 📜 版本演进小结

自动装配的机制本身稳定，但**配置类的注册方式**经历了重要演进，这是理解现代Spring Boot（3.x）的关键：

| 版本 | 注册文件 | 关键特点 |
| :--- | :--- | :--- |
| **1.x ~ 2.6** | `META-INF/spring.factories` | 基于键值对，动态扫描，加载所有声明。 |
| **2.7** | 同时支持两者 | 引入`.imports`文件作为新标准，兼容旧方式。 |
| **3.x** | `META-INF/spring/...AutoConfiguration.imports` | **仅支持新文件**，静态声明，更清晰高效。 |

Spring Boot自动装配的本质，是一套**由`@EnableAutoConfiguration`触发、通过SPI机制加载候选配置、并借助条件注解进行精准筛选的动态JavaConfig配置加载体系**。