# Apache Camel 全面文档

## 目录
1. [简介](#简介)
2. [Apache Camel 是什么](#apache-camel-是什么)
3. [核心概念](#核心概念)
4. [架构组成](#架构组成)
5. [工作原理](#工作原理)
6. [Java DSL 使用方式](#java-dsl-使用方式)
7. [YAML DSL 使用方式](#yaml-dsl-使用方式)
8. [常见使用场景](#常见使用场景)
9. [最佳实践](#最佳实践)
10. [进阶主题](#进阶主题)

---

## 简介

Apache Camel 是一个强大的开源集成框架，基于企业集成模式 (Enterprise Integration Patterns, EIP)。它提供了一种简洁的方式来定义路由和中介规则，支持多种协议和数据格式，帮助开发者轻松实现系统间的集成。

---

## Apache Camel 是什么

Apache Camel 是一个基于规则的路由和中介引擎，它提供了：

- **企业集成模式 (EIP)** 的 Java 对象实现
- **领域特定语言 (DSL)** 用于定义路由规则
- **超过 300+ 组件**，支持各种协议和技术
- **轻量级容器**，可以在多种环境中运行
- **强大的数据转换**和消息处理能力

### 主要特点

1. **多样化的组件库**：支持 HTTP、FTP、JMS、Kafka、数据库等
2. **灵活的 DSL**：Java DSL、XML DSL、YAML DSL
3. **强大的路由引擎**：支持复杂的路由逻辑
4. **开箱即用的 EIP**：分离器、聚合器、内容路由等
5. **易于测试**：内置测试框架
6. **云原生支持**：与 Spring Boot、Quarkus 等集成

---

## 核心概念

### 1. CamelContext

CamelContext 是 Camel 应用的运行时系统，它包含了：
- 路由定义
- 组件配置
- 类型转换器
- 注册表
- 生命周期管理

```text
┌─────────────────────────────────────┐
│        CamelContext                 │
│  ┌───────────────────────────────┐  │
│  │  Routes                       │  │
│  │  Components                   │  │
│  │  Endpoints                    │  │
│  │  Processors                   │  │
│  │  Type Converters              │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
```

### 2. Route (路由)

路由是 Camel 的核心，定义了消息从哪里来、经过什么处理、到哪里去。

**路由的基本结构：**
```
from("source") → process → to("destination")
```

### 3. Endpoint (端点)

端点是 Camel 中的通道，用于发送或接收消息。每个端点都有一个 URI 来标识。

**URI 格式：**
```
component-name:component-specific-uri[?options]
```

**示例：**
- `file:data/inbox` - 文件组件
- `jms:queue:orders` - JMS 队列
- `http://api.example.com/users` - HTTP 端点

### 4. Component (组件)

组件是端点的工厂，负责创建和管理端点。Camel 提供了 300+ 个组件。

### 5. Processor (处理器)

处理器是用于处理和转换消息的组件。

### 6. Exchange (交换对象)

Exchange 是 Camel 中消息的容器，包含：
- **Message In**：输入消息
- **Message Out**：输出消息（可选）
- **Exchange Properties**：交换属性
- **Exception**：异常信息

```text
┌─────────────────────────────────┐
│         Exchange                │
│  ┌───────────────────────────┐  │
│  │  Message (In)             │  │
│  │  - Headers                │  │
│  │  - Body                   │  │
│  │  - Attachments            │  │
│  └───────────────────────────┘  │
│  ┌───────────────────────────┐  │
│  │  Message (Out - Optional) │  │
│  └───────────────────────────┘  │
│  - Properties                   │
│  - Exception                    │
└─────────────────────────────────┘
```

### 7. Message (消息)

Message 包含：
- **Headers**：消息头（元数据）
- **Body**：消息体（实际数据）
- **Attachments**：附件

---

## 架构组成

### 整体架构图

```text
┌──────────────────────────────────────────────────────────────┐
│                     Apache Camel 架构                         │
├──────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌────────────────────────────────────────────────────┐     │
│  │              CamelContext (容器)                   │     │
│  │                                                     │     │
│  │  ┌──────────────────────────────────────────┐     │     │
│  │  │          路由定义 (Routes)                │     │     │
│  │  │                                           │     │     │
│  │  │  Route 1: from → process → to            │     │     │
│  │  │  Route 2: from → filter → choice → to    │     │     │
│  │  │  Route 3: from → split → aggregate → to  │     │     │
│  │  │                                           │     │     │
│  │  └──────────────────────────────────────────┘     │     │
│  │                                                     │     │
│  │  ┌──────────────────────────────────────────┐     │     │
│  │  │          组件注册表 (Components)          │     │     │
│  │  │                                           │     │     │
│  │  │  - File Component                        │     │     │
│  │  │  - HTTP Component                        │     │     │
│  │  │  - JMS Component                         │     │     │
│  │  │  - Kafka Component                       │     │     │
│  │  │  - Database Component                    │     │     │
│  │  │  - ... (300+ 组件)                       │     │     │
│  │  │                                           │     │     │
│  │  └──────────────────────────────────────────┘     │     │
│  │                                                     │     │
│  │  ┌──────────────────────────────────────────┐     │     │
│  │  │      企业集成模式 (EIP)                   │     │     │
│  │  │                                           │     │     │
│  │  │  - Content-Based Router                  │     │     │
│  │  │  - Message Filter                        │     │     │
│  │  │  - Splitter                              │     │     │
│  │  │  - Aggregator                            │     │     │
│  │  │  - Recipient List                        │     │     │
│  │  │  - Wire Tap                              │     │     │
│  │  │  - Multicast                             │     │     │
│  │  │                                           │     │     │
│  │  └──────────────────────────────────────────┘     │     │
│  │                                                     │     │
│  │  ┌──────────────────────────────────────────┐     │     │
│  │  │      类型转换器 (Type Converters)         │     │     │
│  │  └──────────────────────────────────────────┘     │     │
│  │                                                     │     │
│  │  ┌──────────────────────────────────────────┐     │     │
│  │  │      数据格式 (Data Formats)              │     │     │
│  │  │  - JSON, XML, CSV, Avro, Protobuf...    │     │     │
│  │  └──────────────────────────────────────────┘     │     │
│  │                                                     │     │
│  └────────────────────────────────────────────────────┘     │
│                                                               │
└──────────────────────────────────────────────────────────────┘
```

### 核心组件层次

1. **路由层 (Routing Layer)**
   - 定义消息流
   - 实现 EIP
   - 路由逻辑

2. **处理层 (Processing Layer)**
   - 消息转换
   - 数据格式化
   - 业务逻辑处理

3. **组件层 (Component Layer)**
   - 连接外部系统
   - 协议适配
   - 数据源集成

4. **基础层 (Infrastructure Layer)**
   - 类型转换
   - 注册表
   - 生命周期管理

---

## 工作原理

### 消息流转过程

```text
┌─────────┐      ┌──────────┐      ┌──────────┐      ┌─────────┐
│ Source  │ ───> │ Consumer │ ───> │ Exchange │ ───> │ Route   │
│ System  │      │ Endpoint │      │          │      │         │
└─────────┘      └──────────┘      └──────────┘      └─────────┘
                                                            │
                                                            ▼
┌─────────┐      ┌──────────┐      ┌──────────┐      ┌─────────┐
│ Target  │ <─── │ Producer │ <─── │ Exchange │ <─── │ Process │
│ System  │      │ Endpoint │      │ (Updated)│      │ Chain   │
└─────────┘      └──────────┘      └──────────┘      └─────────┘
```

### 详细执行流程

1. **消息接收阶段**
   ```
   Consumer Endpoint 监听数据源
        ↓
   接收到新消息
        ↓
   创建 Exchange 对象
        ↓
   将消息数据放入 Exchange.In
   ```

2. **路由处理阶段**
   ```
   Exchange 进入路由
        ↓
   经过 Processor 链
        ↓
   每个 Processor 处理 Exchange
        ↓
   可能修改 Headers、Body、Properties
   ```

3. **消息发送阶段**
   ```
   Exchange 到达目标 Endpoint
        ↓
   Producer 从 Exchange 提取数据
        ↓
   发送到目标系统
   ```

### 路由引擎工作机制

```java
// 简化的路由执行逻辑
while (exchange has next processor) {
    Processor processor = getNextProcessor();
    
    // 前置处理
    onBeforeProcess(exchange);
    
    // 执行处理器
    processor.process(exchange);
    
    // 后置处理
    onAfterProcess(exchange);
    
    // 检查是否有异常
    if (exchange.hasException()) {
        handleException(exchange);
    }
}
```

---

## Java DSL 使用方式

### 1. 项目设置

#### Maven 依赖

```xml
<dependencies>
    <!-- Camel Core -->
    <dependency>
        <groupId>org.apache.camel</groupId>
        <artifactId>camel-core</artifactId>
        <version>4.3.0</version>
    </dependency>
    
    <!-- Spring Boot 集成 -->
    <dependency>
        <groupId>org.apache.camel.springboot</groupId>
        <artifactId>camel-spring-boot-starter</artifactId>
        <version>4.3.0</version>
    </dependency>
    
    <!-- 常用组件 -->
    <dependency>
        <groupId>org.apache.camel</groupId>
        <artifactId>camel-http</artifactId>
        <version>4.3.0</version>
    </dependency>
    
    <dependency>
        <groupId>org.apache.camel</groupId>
        <artifactId>camel-jackson</artifactId>
        <version>4.3.0</version>
    </dependency>
</dependencies>
```

#### Gradle 依赖

```gradle
dependencies {
    implementation 'org.apache.camel:camel-core:4.3.0'
    implementation 'org.apache.camel.springboot:camel-spring-boot-starter:4.3.0'
    implementation 'org.apache.camel:camel-http:4.3.0'
    implementation 'org.apache.camel:camel-jackson:4.3.0'
}
```

### 2. 基础路由示例

#### 简单的文件复制路由

```java
import org.apache.camel.builder.RouteBuilder;

public class FileRouteBuilder extends RouteBuilder {
    
    @Override
    public void configure() throws Exception {
        // 简单的文件移动路由
        from("file:data/inbox?noop=true")
            .log("接收到文件: ${header.CamelFileName}")
            .to("file:data/outbox");
    }
}
```

#### 启动 Camel 应用

```java
import org.apache.camel.CamelContext;
import org.apache.camel.impl.DefaultCamelContext;

public class CamelApplication {
    
    public static void main(String[] args) throws Exception {
        // 创建 CamelContext
        CamelContext context = new DefaultCamelContext();
        
        // 添加路由
        context.addRoutes(new FileRouteBuilder());
        
        // 启动
        context.start();
        
        // 保持运行
        Thread.sleep(10000);
        
        // 停止
        context.stop();
    }
}
```

### 3. Spring Boot 集成

#### 主应用类

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class CamelSpringBootApplication {
    
    public static void main(String[] args) {
        SpringApplication.run(CamelSpringBootApplication.class, args);
    }
}
```

#### 路由配置

```java
import org.apache.camel.builder.RouteBuilder;
import org.springframework.stereotype.Component;

@Component
public class MyRouteBuilder extends RouteBuilder {
    
    @Override
    public void configure() throws Exception {
        // 从 REST 端点接收数据
        from("timer:hello?period=5000")
            .setBody(constant("Hello from Camel!"))
            .log("消息: ${body}")
            .to("log:myLogger");
    }
}
```

### 4. 常用路由模式

#### 内容基于路由 (Content-Based Router)

```java
from("direct:orders")
    .choice()
        .when(header("orderType").isEqualTo("priority"))
            .log("处理优先订单")
            .to("jms:queue:priority-orders")
        .when(header("orderType").isEqualTo("standard"))
            .log("处理标准订单")
            .to("jms:queue:standard-orders")
        .otherwise()
            .log("处理默认订单")
            .to("jms:queue:default-orders")
    .end();
```

#### 消息过滤器 (Message Filter)

```java
from("file:data/inbox")
    .filter(header("CamelFileName").endsWith(".xml"))
        .log("处理 XML 文件: ${header.CamelFileName}")
        .to("file:data/xml-outbox");
```

#### 消息分离器 (Splitter)

```java
from("file:data/orders?noop=true")
    .unmarshal().csv()  // 解析 CSV
    .split(body())      // 分割每一行
        .log("处理订单行: ${body}")
        .to("jms:queue:order-items")
    .end();
```

#### 消息聚合器 (Aggregator)

```java
from("jms:queue:order-items")
    .aggregate(header("orderId"), new ArrayListAggregationStrategy())
        .completionSize(10)  // 聚合 10 条消息
        .completionTimeout(5000)  // 或 5 秒超时
        .log("聚合完成，订单项数: ${body.size}")
        .to("jms:queue:completed-orders");
```

#### 多播 (Multicast)

```java
from("direct:broadcast")
    .multicast()
        .to("direct:channel1", "direct:channel2", "direct:channel3")
    .end();
```

#### 收件人列表 (Recipient List)

```java
from("direct:dynamic-routing")
    .setHeader("recipients", constant("direct:a,direct:b,direct:c"))
    .recipientList(header("recipients"));
```

### 5. 消息转换

#### 简单转换

```java
from("direct:transform")
    .transform(body().append(" - 已处理"))
    .log("转换后: ${body}");
```

#### 使用 Processor

```java
from("direct:custom-process")
    .process(exchange -> {
        String body = exchange.getIn().getBody(String.class);
        String transformed = body.toUpperCase();
        exchange.getIn().setBody(transformed);
        exchange.getIn().setHeader("processed", true);
    })
    .to("direct:next");
```

#### Bean 方法调用

```java
// Bean 类
public class OrderProcessor {
    public Order processOrder(Order order) {
        order.setStatus("PROCESSED");
        order.setProcessedDate(new Date());
        return order;
    }
}

// 路由配置
from("direct:orders")
    .bean(OrderProcessor.class, "processOrder")
    .to("jms:queue:processed-orders");
```

### 6. 数据格式转换

#### JSON 处理

```java
import org.apache.camel.model.dataformat.JsonLibrary;

from("file:data/json-inbox")
    .unmarshal().json(JsonLibrary.Jackson, Order.class)
    .log("订单 ID: ${body.id}")
    .process(exchange -> {
        Order order = exchange.getIn().getBody(Order.class);
        // 处理订单对象
    })
    .marshal().json(JsonLibrary.Jackson)
    .to("file:data/json-outbox");
```

#### XML 处理

```java
import org.apache.camel.model.dataformat.JaxbDataFormat;

JaxbDataFormat jaxb = new JaxbDataFormat("com.example.model");

from("file:data/xml-inbox")
    .unmarshal(jaxb)
    .log("解析的对象: ${body}")
    .marshal(jaxb)
    .to("file:data/xml-outbox");
```

#### CSV 处理

```java
from("file:data/csv-inbox")
    .unmarshal().csv()
    .split(body())
        .log("CSV 行: ${body}")
        .to("jms:queue:csv-records");
```

### 7. 错误处理

#### 全局异常处理

```java
public class MyRouteBuilder extends RouteBuilder {
    
    @Override
    public void configure() throws Exception {
        // 全局错误处理
        onException(IOException.class)
            .log("发生 IO 异常: ${exception.message}")
            .handled(true)
            .to("file:data/error");
        
        onException(Exception.class)
            .log("发生异常: ${exception.message}")
            .maximumRedeliveries(3)
            .redeliveryDelay(1000)
            .to("jms:queue:error");
        
        // 路由定义
        from("file:data/inbox")
            .to("direct:process");
    }
}
```

#### 死信通道 (Dead Letter Channel)

```java
errorHandler(deadLetterChannel("jms:queue:dead-letter")
    .maximumRedeliveries(3)
    .redeliveryDelay(2000)
    .useExponentialBackOff()
    .backOffMultiplier(2));

from("jms:queue:orders")
    .to("bean:orderProcessor");
```

#### Try-Catch-Finally

```java
from("direct:safe-route")
    .doTry()
        .to("http://api.example.com/users")
        .log("API 调用成功")
    .doCatch(HttpOperationFailedException.class)
        .log("HTTP 错误: ${exception.statusCode}")
        .to("direct:fallback")
    .doFinally()
        .log("清理资源")
    .end();
```

### 8. REST API 创建

#### RESTful 服务定义

```java
import org.apache.camel.model.rest.RestBindingMode;

public class RestRouteBuilder extends RouteBuilder {
    
    @Override
    public void configure() throws Exception {
        // REST 配置
        restConfiguration()
            .component("servlet")
            .bindingMode(RestBindingMode.json)
            .dataFormatProperty("prettyPrint", "true")
            .port(8080);
        
        // REST 端点定义
        rest("/api/users")
            .get()
                .to("direct:get-all-users")
            .get("/{id}")
                .to("direct:get-user-by-id")
            .post()
                .type(User.class)
                .to("direct:create-user")
            .put("/{id}")
                .type(User.class)
                .to("direct:update-user")
            .delete("/{id}")
                .to("direct:delete-user");
        
        // 路由实现
        from("direct:get-all-users")
            .setBody(constant("[{\"id\":1,\"name\":\"张三\"}]"));
        
        from("direct:get-user-by-id")
            .log("获取用户 ID: ${header.id}")
            .setBody(simple("{\"id\":${header.id},\"name\":\"用户${header.id}\"}"));
        
        from("direct:create-user")
            .log("创建用户: ${body}")
            .setHeader("Location", simple("/api/users/123"))
            .setHeader("CamelHttpResponseCode", constant(201));
    }
}
```

### 9. 定时任务

#### 使用 Timer 组件

```java
from("timer:myTimer?period=10000")
    .setBody(constant("定时任务执行"))
    .log("${body} - ${date:now:yyyy-MM-dd HH:mm:ss}")
    .to("bean:scheduledTaskProcessor");
```

#### 使用 Quartz 调度器

```java
from("quartz://myGroup/myTimer?cron=0+0/5+*+*+*+?")
    .log("Quartz 定时任务执行")
    .to("direct:scheduled-job");
```

### 10. 数据库集成

#### SQL 查询

```java
from("timer:db-poll?period=30000")
    .to("sql:select * from orders where status = 'PENDING'?dataSource=#dataSource")
    .split(body())
        .log("订单: ${body}")
        .to("direct:process-order");
```

#### JPA 操作

```java
from("direct:save-entity")
    .to("jpa:com.example.model.Order?usePersist=true");

from("timer:fetch?period=60000")
    .to("jpa:com.example.model.Order?namedQuery=findAllOrders")
    .split(body())
        .log("查询到订单: ${body}");
```

### 11. 消息队列集成

#### JMS (ActiveMQ)

```java
from("jms:queue:incoming-orders")
    .log("接收到 JMS 消息: ${body}")
    .to("direct:process-order");

from("direct:send-to-queue")
    .to("jms:queue:outgoing-orders");
```

#### Kafka

```java
from("kafka:my-topic?brokers=localhost:9092&groupId=my-group")
    .log("接收到 Kafka 消息: ${body}")
    .to("direct:process-message");

from("direct:send-to-kafka")
    .to("kafka:output-topic?brokers=localhost:9092");
```

### 12. 事务处理

```java
import org.apache.camel.spring.SpringRouteBuilder;
import org.springframework.transaction.annotation.Transactional;

public class TransactionalRoute extends SpringRouteBuilder {
    
    @Override
    public void configure() throws Exception {
        from("jms:queue:orders?transacted=true")
            .transacted()
            .to("sql:insert into orders values(:#${body.id}, :#${body.name})")
            .to("jms:queue:order-processed");
    }
}
```

---

## YAML DSL 使用方式

### 1. YAML 配置基础

#### 项目依赖

```xml
<dependency>
    <groupId>org.apache.camel</groupId>
    <artifactId>camel-yaml-dsl</artifactId>
    <version>4.3.0</version>
</dependency>
```

### 2. 基础路由配置

#### 简单文件路由 (application.yaml)

```yaml
# Camel 路由配置
- route:
    id: file-copy-route
    from:
      uri: "file:data/inbox"
      parameters:
        noop: true
    steps:
      - log:
          message: "接收到文件: ${header.CamelFileName}"
      - to:
          uri: "file:data/outbox"
```

### 3. 多路由配置

```yaml
# 多个路由定义
- route:
    id: route-1
    from:
      uri: "timer:hello"
      parameters:
        period: 5000
    steps:
      - set-body:
          constant: "Hello from YAML!"
      - log:
          message: "${body}"
      - to:
          uri: "log:myLogger"

- route:
    id: route-2
    from:
      uri: "direct:start"
    steps:
      - transform:
          simple: "${body} - 已处理"
      - to:
          uri: "mock:result"
```

### 4. 内容基于路由

```yaml
- route:
    id: content-based-router
    from:
      uri: "direct:orders"
    steps:
      - choice:
          when:
            - simple: "${header.orderType} == 'priority'"
              steps:
                - log:
                    message: "处理优先订单"
                - to:
                    uri: "jms:queue:priority-orders"
            - simple: "${header.orderType} == 'standard'"
              steps:
                - log:
                    message: "处理标准订单"
                - to:
                    uri: "jms:queue:standard-orders"
          otherwise:
            steps:
              - log:
                  message: "处理默认订单"
              - to:
                  uri: "jms:queue:default-orders"
```

### 5. 消息过滤器

```yaml
- route:
    id: filter-route
    from:
      uri: "file:data/inbox"
    steps:
      - filter:
          simple: "${header.CamelFileName} ends with '.xml'"
      - log:
          message: "处理 XML 文件: ${header.CamelFileName}"
      - to:
          uri: "file:data/xml-outbox"
```

### 6. 消息分离器

```yaml
- route:
    id: splitter-route
    from:
      uri: "file:data/orders"
      parameters:
        noop: true
    steps:
      - unmarshal:
          csv: {}
      - split:
          simple: "${body}"
          steps:
            - log:
                message: "处理订单行: ${body}"
            - to:
                uri: "jms:queue:order-items"
```

### 7. 消息聚合器

```yaml
- route:
    id: aggregator-route
    from:
      uri: "jms:queue:order-items"
    steps:
      - aggregate:
          correlation-expression:
            simple: "${header.orderId}"
          aggregation-strategy: "#myAggregationStrategy"
          completion-size: 10
          completion-timeout: 5000
          steps:
            - log:
                message: "聚合完成，订单项数: ${body.size}"
            - to:
                uri: "jms:queue:completed-orders"
```

### 8. 多播

```yaml
- route:
    id: multicast-route
    from:
      uri: "direct:broadcast"
    steps:
      - multicast:
          steps:
            - to:
                uri: "direct:channel1"
            - to:
                uri: "direct:channel2"
            - to:
                uri: "direct:channel3"
```

### 9. 数据格式转换

#### JSON 处理

```yaml
- route:
    id: json-route
    from:
      uri: "file:data/json-inbox"
    steps:
      - unmarshal:
          json:
            library: Jackson
            unmarshal-type: com.example.model.Order
      - log:
          message: "订单 ID: ${body.id}"
      - marshal:
          json:
            library: Jackson
      - to:
          uri: "file:data/json-outbox"
```

#### XML 处理

```yaml
- route:
    id: xml-route
    from:
      uri: "file:data/xml-inbox"
    steps:
      - unmarshal:
          jaxb:
            context-path: "com.example.model"
      - log:
          message: "解析的对象: ${body}"
      - marshal:
          jaxb:
            context-path: "com.example.model"
      - to:
          uri: "file:data/xml-outbox"
```

### 10. 错误处理

```yaml
- route:
    id: error-handling-route
    on-exception:
      - on-exception:
          handled:
            constant: true
          exception:
            - java.io.IOException
          steps:
            - log:
                message: "发生 IO 异常: ${exception.message}"
            - to:
                uri: "file:data/error"
      - on-exception:
          maximum-redeliveries: 3
          redelivery-delay: 1000
          exception:
            - java.lang.Exception
          steps:
            - log:
                message: "发生异常: ${exception.message}"
            - to:
                uri: "jms:queue:error"
    from:
      uri: "file:data/inbox"
    steps:
      - to:
          uri: "direct:process"
```

### 11. REST API 配置

```yaml
# REST 配置
- rest-configuration:
    component: servlet
    binding-mode: json
    data-format-property:
      prettyPrint: true
    port: 8080

# REST 端点定义
- rest:
    path: "/api/users"
    get:
      - path: "/"
        to: "direct:get-all-users"
      - path: "/{id}"
        to: "direct:get-user-by-id"
    post:
      - path: "/"
        type: "com.example.model.User"
        to: "direct:create-user"
    put:
      - path: "/{id}"
        type: "com.example.model.User"
        to: "direct:update-user"
    delete:
      - path: "/{id}"
        to: "direct:delete-user"

# 路由实现
- route:
    id: get-all-users
    from:
      uri: "direct:get-all-users"
    steps:
      - set-body:
          constant: '[{"id":1,"name":"张三"}]'

- route:
    id: get-user-by-id
    from:
      uri: "direct:get-user-by-id"
    steps:
      - log:
          message: "获取用户 ID: ${header.id}"
      - set-body:
          simple: '{"id":${header.id},"name":"用户${header.id}"}'
```

### 12. 定时任务

```yaml
- route:
    id: timer-route
    from:
      uri: "timer:myTimer"
      parameters:
        period: 10000
    steps:
      - set-body:
          constant: "定时任务执行"
      - log:
          message: "${body} - ${date:now:yyyy-MM-dd HH:mm:ss}"
      - to:
          uri: "bean:scheduledTaskProcessor"

- route:
    id: quartz-route
    from:
      uri: "quartz://myGroup/myTimer"
      parameters:
        cron: "0 0/5 * * * ?"
    steps:
      - log:
          message: "Quartz 定时任务执行"
      - to:
          uri: "direct:scheduled-job"
```

### 13. 数据库集成

```yaml
- route:
    id: db-poll-route
    from:
      uri: "timer:db-poll"
      parameters:
        period: 30000
    steps:
      - to:
          uri: "sql:select * from orders where status = 'PENDING'"
          parameters:
            dataSource: "#dataSource"
      - split:
          simple: "${body}"
          steps:
            - log:
                message: "订单: ${body}"
            - to:
                uri: "direct:process-order"
```

### 14. 消息队列集成

#### Kafka 配置

```yaml
- route:
    id: kafka-consumer-route
    from:
      uri: "kafka:my-topic"
      parameters:
        brokers: "localhost:9092"
        groupId: "my-group"
    steps:
      - log:
          message: "接收到 Kafka 消息: ${body}"
      - to:
          uri: "direct:process-message"

- route:
    id: kafka-producer-route
    from:
      uri: "direct:send-to-kafka"
    steps:
      - to:
          uri: "kafka:output-topic"
          parameters:
            brokers: "localhost:9092"
```

### 15. 完整应用示例

#### application.yaml (Spring Boot)

```yaml
# Spring Boot 配置
spring:
  application:
    name: camel-yaml-app

# Camel 配置
camel:
  springboot:
    name: MyCamelApplication
  component:
    file:
      basic-property-binding: true

# 路由配置
- beans:
    - name: myProcessor
      type: com.example.MyProcessor

- route:
    id: main-route
    from:
      uri: "timer:tick"
      parameters:
        period: 10000
    steps:
      - set-header:
          name: timestamp
          simple: "${date:now:yyyy-MM-dd HH:mm:ss}"
      - set-body:
          constant: "处理消息"
      - log:
          message: "时间: ${header.timestamp}, 消息: ${body}"
      - to:
          uri: "direct:process"

- route:
    id: process-route
    from:
      uri: "direct:process"
    steps:
      - choice:
          when:
            - simple: "${header.timestamp} contains '00:00'"
              steps:
                - log:
                    message: "整点触发"
                - to:
                    uri: "bean:myProcessor?method=processHourly"
          otherwise:
            steps:
              - log:
                  message: "常规处理"
              - to:
                  uri: "bean:myProcessor?method=processNormal"
```

---

## 常见使用场景

### 1. 文件集成场景

#### 场景：监控文件夹并处理新文件

**Java 实现：**

```java
from("file:data/inbox?noop=false&move=.processed")
    .log("处理文件: ${header.CamelFileName}")
    .choice()
        .when(header("CamelFileName").endsWith(".csv"))
            .to("direct:process-csv")
        .when(header("CamelFileName").endsWith(".xml"))
            .to("direct:process-xml")
        .when(header("CamelFileName").endsWith(".json"))
            .to("direct:process-json")
        .otherwise()
            .log("未知文件类型")
            .to("file:data/unknown")
    .end();
```

**YAML 实现：**

```yaml
- route:
    from:
      uri: "file:data/inbox"
      parameters:
        noop: false
        move: ".processed"
    steps:
      - log:
          message: "处理文件: ${header.CamelFileName}"
      - choice:
          when:
            - simple: "${header.CamelFileName} ends with '.csv'"
              steps:
                - to: "direct:process-csv"
            - simple: "${header.CamelFileName} ends with '.xml'"
              steps:
                - to: "direct:process-xml"
            - simple: "${header.CamelFileName} ends with '.json'"
              steps:
                - to: "direct:process-json"
          otherwise:
            steps:
              - log: "未知文件类型"
              - to: "file:data/unknown"
```

### 2. REST API 集成场景

#### 场景：调用外部 API 并处理响应

**Java 实现：**

```java
from("timer:api-poll?period=60000")
    .setHeader("CamelHttpMethod", constant("GET"))
    .to("https://api.example.com/users?bridgeEndpoint=true")
    .unmarshal().json(JsonLibrary.Jackson, UserList.class)
    .split(body())
        .log("用户: ${body.name}")
        .to("jpa:com.example.model.User")
    .end();
```

**YAML 实现：**

```yaml
- route:
    from:
      uri: "timer:api-poll"
      parameters:
        period: 60000
    steps:
      - set-header:
          name: CamelHttpMethod
          constant: "GET"
      - to:
          uri: "https://api.example.com/users"
          parameters:
            bridgeEndpoint: true
      - unmarshal:
          json:
            library: Jackson
            unmarshal-type: com.example.model.UserList
      - split:
          simple: "${body}"
          steps:
            - log:
                message: "用户: ${body.name}"
            - to:
                uri: "jpa:com.example.model.User"
```

### 3. 消息队列集成场景

#### 场景：Kafka 到数据库的数据管道

**Java 实现：**

```java
from("kafka:orders?brokers=localhost:9092&groupId=order-processor")
    .log("接收到订单消息: ${body}")
    .unmarshal().json(JsonLibrary.Jackson, Order.class)
    .process(exchange -> {
        Order order = exchange.getIn().getBody(Order.class);
        order.setProcessedDate(new Date());
        order.setStatus("PROCESSING");
    })
    .to("sql:insert into orders (id, customer, amount, status, processed_date) " +
        "values (:#${body.id}, :#${body.customer}, :#${body.amount}, " +
        ":#${body.status}, :#${body.processedDate})?dataSource=#dataSource")
    .log("订单已保存到数据库")
    .to("kafka:processed-orders?brokers=localhost:9092");
```

**YAML 实现：**

```yaml
- route:
    from:
      uri: "kafka:orders"
      parameters:
        brokers: "localhost:9092"
        groupId: "order-processor"
    steps:
      - log:
          message: "接收到订单消息: ${body}"
      - unmarshal:
          json:
            library: Jackson
            unmarshal-type: com.example.model.Order
      - to:
          uri: "bean:orderProcessor?method=process"
      - to:
          uri: "sql:insert into orders (id, customer, amount, status, processed_date) values (:#${body.id}, :#${body.customer}, :#${body.amount}, :#${body.status}, :#${body.processedDate})"
          parameters:
            dataSource: "#dataSource"
      - log:
          message: "订单已保存到数据库"
      - to:
          uri: "kafka:processed-orders"
          parameters:
            brokers: "localhost:9092"
```

### 4. 数据转换场景

#### 场景：CSV 到 JSON 转换

**Java 实现：**

```java
from("file:data/csv-inbox?noop=false&move=.done")
    .unmarshal().csv()
    .process(exchange -> {
        List<List<String>> csvData = exchange.getIn().getBody(List.class);
        List<Map<String, String>> jsonData = new ArrayList<>();
        
        // 假设第一行是表头
        List<String> headers = csvData.get(0);
        
        for (int i = 1; i < csvData.size(); i++) {
            Map<String, String> row = new HashMap<>();
            List<String> values = csvData.get(i);
            
            for (int j = 0; j < headers.size(); j++) {
                row.put(headers.get(j), values.get(j));
            }
            
            jsonData.add(row);
        }
        
        exchange.getIn().setBody(jsonData);
    })
    .marshal().json(JsonLibrary.Jackson)
    .to("file:data/json-outbox?fileName=${header.CamelFileName}.json");
```

### 5. 批量处理场景

#### 场景：批量处理数据库记录

**Java 实现：**

```java
from("timer:batch-job?period=300000")  // 每 5 分钟
    .to("sql:select * from pending_orders?dataSource=#dataSource")
    .split(body())
        .parallelProcessing()
        .to("direct:process-single-order")
    .end()
    .log("批量处理完成");

from("direct:process-single-order")
    .log("处理订单 ID: ${body[ID]}")
    .to("bean:orderProcessor")
    .to("sql:update orders set status='PROCESSED' " +
        "where id=:#${body.id}?dataSource=#dataSource");
```

### 6. 微服务编排场景

#### 场景：调用多个微服务并聚合结果

**Java 实现：**

```java
from("direct:orchestrate")
    .multicast()
        .parallelProcessing()
        .aggregationStrategy(new GroupedExchangeAggregationStrategy())
        .to("direct:call-user-service", 
            "direct:call-order-service", 
            "direct:call-inventory-service")
    .end()
    .process(exchange -> {
        // 聚合所有服务的响应
        List<Exchange> exchanges = exchange.getIn().getBody(List.class);
        Map<String, Object> result = new HashMap<>();
        
        result.put("user", exchanges.get(0).getIn().getBody());
        result.put("orders", exchanges.get(1).getIn().getBody());
        result.put("inventory", exchanges.get(2).getIn().getBody());
        
        exchange.getIn().setBody(result);
    })
    .marshal().json()
    .to("direct:response");

from("direct:call-user-service")
    .setHeader("CamelHttpMethod", constant("GET"))
    .to("http://user-service:8081/api/users/${header.userId}");

from("direct:call-order-service")
    .setHeader("CamelHttpMethod", constant("GET"))
    .to("http://order-service:8082/api/orders?userId=${header.userId}");

from("direct:call-inventory-service")
    .setHeader("CamelHttpMethod", constant("GET"))
    .to("http://inventory-service:8083/api/inventory");
```

---

## 最佳实践

### 1. 路由设计原则

#### ✅ 单一职责原则

```java
// 好的做法：每个路由做一件事
from("file:inbox")
    .to("direct:validate");

from("direct:validate")
    .to("bean:validator")
    .to("direct:transform");

from("direct:transform")
    .to("bean:transformer")
    .to("direct:persist");

// 不好的做法：一个路由做太多事
from("file:inbox")
    .to("bean:validator")
    .to("bean:transformer")
    .to("bean:enricher")
    .to("bean:persister")
    .to("bean:notifier");
```

#### ✅ 使用有意义的路由 ID

```java
// 好的做法
from("timer:poll")
    .routeId("customer-data-sync-job")
    .to("direct:fetch-customers");

// 不好的做法
from("timer:poll")
    .routeId("route1")
    .to("direct:process");
```

### 2. 错误处理策略

#### ✅ 使用适当的错误处理机制

```java
// 针对不同异常采用不同策略
onException(ValidationException.class)
    .handled(true)
    .log("验证失败: ${exception.message}")
    .to("direct:validation-error");

onException(IOException.class)
    .maximumRedeliveries(3)
    .redeliveryDelay(1000)
    .useExponentialBackOff()
    .log("IO 异常，正在重试");

onException(Exception.class)
    .handled(false)
    .log("严重错误: ${exception.stacktrace}")
    .to("direct:alert");
```

### 3. 性能优化

#### ✅ 使用并行处理

```java
from("file:data/inbox")
    .split(body().tokenize("\n"))
        .parallelProcessing()
        .streaming()
        .to("direct:process-line")
    .end();
```

#### ✅ 使用流式处理大文件

```java
from("file:large-files")
    .split(body().tokenize("\n"))
        .streaming()  // 不将整个文件加载到内存
        .to("direct:process");
```

#### ✅ 合理使用线程池

```java
from("jms:queue:orders")
    .threads(10, 20)  // 核心 10 线程，最大 20 线程
    .to("direct:process-order");
```

### 4. 消息转换优化

#### ✅ 避免不必要的转换

```java
// 好的做法：直接处理
from("file:data")
    .process(exchange -> {
        InputStream is = exchange.getIn().getBody(InputStream.class);
        // 流式处理
    });

// 不好的做法：多次转换
from("file:data")
    .convertBodyTo(String.class)
    .convertBodyTo(byte[].class)
    .process(...);
```

### 5. 资源管理

#### ✅ 正确关闭资源

```java
from("file:data")
    .process(exchange -> {
        try (InputStream is = exchange.getIn().getBody(InputStream.class)) {
            // 处理流
        }
    });
```

#### ✅ 使用连接池

```java
// 配置数据源连接池
@Bean
public DataSource dataSource() {
    HikariConfig config = new HikariConfig();
    config.setJdbcUrl("jdbc:mysql://localhost:3306/mydb");
    config.setMaximumPoolSize(20);
    config.setMinimumIdle(5);
    return new HikariDataSource(config);
}
```

### 6. 日志记录

#### ✅ 使用适当的日志级别

```java
from("direct:process")
    .log(LoggingLevel.DEBUG, "开始处理: ${body}")
    .to("bean:processor")
    .log(LoggingLevel.INFO, "处理完成: ${header.result}")
    .choice()
        .when(header("error").isNotNull())
            .log(LoggingLevel.ERROR, "处理失败: ${header.error}")
    .end();
```

#### ✅ 记录关键信息

```java
from("jms:queue:orders")
    .log("订单 ID: ${body.id}, 客户: ${body.customer}, 金额: ${body.amount}")
    .to("direct:process");
```

### 7. 测试策略

#### ✅ 编写单元测试

```java
public class MyRouteTest extends CamelTestSupport {
    
    @Test
    public void testRoute() throws Exception {
        // 发送测试消息
        template.sendBody("direct:start", "Test Message");
        
        // 验证结果
        MockEndpoint mock = getMockEndpoint("mock:result");
        mock.expectedMessageCount(1);
        mock.expectedBodiesReceived("Test Message - Processed");
        
        assertMockEndpointsSatisfied();
    }
    
    @Override
    protected RouteBuilder createRouteBuilder() throws Exception {
        return new RouteBuilder() {
            @Override
            public void configure() throws Exception {
                from("direct:start")
                    .transform(body().append(" - Processed"))
                    .to("mock:result");
            }
        };
    }
}
```

### 8. 配置管理

#### ✅ 外部化配置

```yaml
# application.yaml
camel:
  component:
    kafka:
      brokers: ${KAFKA_BROKERS:localhost:9092}
    file:
      directory: ${FILE_DIRECTORY:/data}

my:
  app:
    api-url: ${API_URL:http://localhost:8080}
    batch-size: ${BATCH_SIZE:100}
```

```java
@Component
public class MyRoute extends RouteBuilder {
    
    @Value("${my.app.api-url}")
    private String apiUrl;
    
    @Value("${my.app.batch-size}")
    private int batchSize;
    
    @Override
    public void configure() throws Exception {
        from("timer:poll?period=60000")
            .to(apiUrl)
            .split(body())
                .aggregate(constant(true), new GroupedBodyAggregationStrategy())
                .completionSize(batchSize)
                .to("direct:process-batch");
    }
}
```

### 9. 安全性

#### ✅ 使用加密

```java
// 加密敏感数据
from("direct:sensitive")
    .marshal().crypto("AES", "MySecretKey")
    .to("file:secure");

// 解密
from("file:secure")
    .unmarshal().crypto("AES", "MySecretKey")
    .to("direct:process");
```

#### ✅ 使用 HTTPS

```java
from("timer:poll?period=60000")
    .setHeader("Authorization", constant("Bearer ${token}"))
    .to("https://api.example.com/secure-endpoint?" +
        "sslContextParameters=#sslContext");
```

### 10. 监控和度量

#### ✅ 启用 JMX 监控

```yaml
camel:
  springboot:
    jmx-enabled: true
    management-name-pattern: "org.apache.camel:name=#name#,type=routes,route=#routeId#"
```

#### ✅ 使用 Micrometer 进行度量

```java
@Component
public class MetricsRoute extends RouteBuilder {
    
    @Override
    public void configure() throws Exception {
        from("direct:process")
            .routeId("metrics-route")
            .to("micrometer:counter:orders.processed")
            .process(exchange -> {
                // 处理逻辑
            })
            .to("micrometer:timer:orders.processing.time");
    }
}
```

---

## 进阶主题

### 1. 自定义组件

创建自定义 Camel 组件：

```java
// 组件类
public class MyComponent extends DefaultComponent {
    
    @Override
    protected Endpoint createEndpoint(String uri, String remaining, 
                                     Map<String, Object> parameters) throws Exception {
        MyEndpoint endpoint = new MyEndpoint(uri, this);
        setProperties(endpoint, parameters);
        return endpoint;
    }
}

// 端点类
public class MyEndpoint extends DefaultEndpoint {
    
    public MyEndpoint(String uri, Component component) {
        super(uri, component);
    }
    
    @Override
    public Producer createProducer() throws Exception {
        return new MyProducer(this);
    }
    
    @Override
    public Consumer createConsumer(Processor processor) throws Exception {
        return new MyConsumer(this, processor);
    }
    
    @Override
    public boolean isSingleton() {
        return true;
    }
}

// 生产者类
public class MyProducer extends DefaultProducer {
    
    public MyProducer(Endpoint endpoint) {
        super(endpoint);
    }
    
    @Override
    public void process(Exchange exchange) throws Exception {
        // 发送消息的逻辑
        String message = exchange.getIn().getBody(String.class);
        // ... 处理消息
    }
}

// 消费者类
public class MyConsumer extends DefaultConsumer {
    
    public MyConsumer(Endpoint endpoint, Processor processor) {
        super(endpoint, processor);
    }
    
    @Override
    protected void doStart() throws Exception {
        super.doStart();
        // 启动消费者逻辑
    }
}
```

### 2. 自定义数据格式

```java
public class MyDataFormat implements DataFormat {
    
    @Override
    public void marshal(Exchange exchange, Object graph, OutputStream stream) 
            throws Exception {
        // 序列化逻辑
        String data = convertToCustomFormat(graph);
        stream.write(data.getBytes());
    }
    
    @Override
    public Object unmarshal(Exchange exchange, InputStream stream) 
            throws Exception {
        // 反序列化逻辑
        String data = IOUtils.toString(stream, "UTF-8");
        return parseFromCustomFormat(data);
    }
    
    private String convertToCustomFormat(Object obj) {
        // 自定义转换逻辑
        return obj.toString();
    }
    
    private Object parseFromCustomFormat(String data) {
        // 自定义解析逻辑
        return data;
    }
}

// 使用自定义数据格式
from("file:data/inbox")
    .unmarshal(new MyDataFormat())
    .to("direct:process");
```

### 3. 自定义类型转换器

```java
@Converter
public class MyTypeConverter {
    
    @Converter
    public static MyObject toMyObject(String text) {
        MyObject obj = new MyObject();
        // 转换逻辑
        return obj;
    }
    
    @Converter
    public static String fromMyObject(MyObject obj) {
        // 转换逻辑
        return obj.toString();
    }
}

// 注册转换器
@Bean
public CamelContextConfiguration contextConfiguration() {
    return new CamelContextConfiguration() {
        @Override
        public void beforeApplicationStart(CamelContext context) {
            context.getTypeConverterRegistry()
                .addTypeConverters(new MyTypeConverter());
        }
        
        @Override
        public void afterApplicationStart(CamelContext camelContext) {
            // 可选的后置处理
        }
    };
}
```

### 4. 自定义聚合策略

```java
public class CustomAggregationStrategy implements AggregationStrategy {
    
    @Override
    public Exchange aggregate(Exchange oldExchange, Exchange newExchange) {
        if (oldExchange == null) {
            return newExchange;
        }
        
        // 自定义聚合逻辑
        List<Object> body = oldExchange.getIn().getBody(List.class);
        if (body == null) {
            body = new ArrayList<>();
        }
        
        body.add(newExchange.getIn().getBody());
        oldExchange.getIn().setBody(body);
        
        return oldExchange;
    }
}

// 使用
from("direct:aggregate")
    .aggregate(header("groupId"), new CustomAggregationStrategy())
        .completionSize(10)
        .to("direct:result");
```

### 5. 动态路由

```java
public class DynamicRouteBuilder extends RouteBuilder {
    
    @Override
    public void configure() throws Exception {
        from("direct:dynamic")
            .dynamicRouter(method(DynamicRouter.class, "route"));
    }
}

public class DynamicRouter {
    
    private int invoked;
    
    public String route(String body, @ExchangeProperties Map<String, Object> properties) {
        invoked++;
        
        if (invoked == 1) {
            return "direct:step1";
        } else if (invoked == 2) {
            return "direct:step2";
        } else if (invoked == 3) {
            return "direct:step3";
        }
        
        // 返回 null 结束动态路由
        return null;
    }
}
```

### 6. 事件通知

```java
@Component
public class MyEventNotifier extends EventNotifierSupport {
    
    @Override
    public void notify(EventObject event) throws Exception {
        if (event instanceof ExchangeCompletedEvent) {
            ExchangeCompletedEvent completed = (ExchangeCompletedEvent) event;
            Exchange exchange = completed.getExchange();
            
            log.info("Exchange 完成: {} ms", 
                     completed.getExchange().getProperty(Exchange.TIMER_FIRED_TIME));
        }
    }
    
    @Override
    public boolean isEnabled(EventObject event) {
        return event instanceof ExchangeCompletedEvent 
            || event instanceof ExchangeFailedEvent;
    }
}

// 注册事件监听器
@Bean
public CamelContextConfiguration eventNotifierConfiguration() {
    return new CamelContextConfiguration() {
        @Override
        public void beforeApplicationStart(CamelContext context) {
            context.getManagementStrategy()
                .addEventNotifier(new MyEventNotifier());
        }
        
        @Override
        public void afterApplicationStart(CamelContext camelContext) {
        }
    };
}
```

### 7. 拦截器

```java
public class MyRouteBuilder extends RouteBuilder {
    
    @Override
    public void configure() throws Exception {
        // 全局拦截器
        interceptFrom()
            .log("拦截输入: ${body}");
        
        interceptSendToEndpoint("jms:*")
            .log("发送到 JMS: ${body}");
        
        // 路由定义
        from("direct:start")
            .to("jms:queue:orders");
    }
}

// 自定义拦截策略
public class MyInterceptStrategy implements InterceptStrategy {
    
    @Override
    public Processor wrapProcessorInInterceptors(CamelContext context,
                                                 ProcessorDefinition<?> definition,
                                                 Processor target,
                                                 Processor nextTarget) throws Exception {
        return new DelegateAsyncProcessor(target) {
            @Override
            public boolean process(Exchange exchange, AsyncCallback callback) {
                // 前置处理
                log.info("处理前: {}", exchange.getIn().getBody());
                
                return super.process(exchange, doneSync -> {
                    // 后置处理
                    log.info("处理后: {}", exchange.getIn().getBody());
                    callback.done(doneSync);
                });
            }
        };
    }
}
```

### 8. 负载均衡

```java
from("direct:load-balance")
    .loadBalance()
        .roundRobin()  // 轮询
        .to("direct:server1", "direct:server2", "direct:server3")
    .end();

// 其他负载均衡策略
from("direct:random-lb")
    .loadBalance()
        .random()  // 随机
        .to("direct:server1", "direct:server2");

from("direct:sticky-lb")
    .loadBalance()
        .sticky(header("userId"))  // 粘性会话
        .to("direct:server1", "direct:server2");

from("direct:weighted-lb")
    .loadBalance()
        .weighted(false, "2,1,1")  // 加权
        .to("direct:server1", "direct:server2", "direct:server3");
```

### 9. 断路器模式

```java
from("direct:circuit-breaker")
    .circuitBreaker()
        .resilience4jConfiguration()
            .failureRateThreshold(50)
            .waitDurationInOpenState(5000)
            .slidingWindowSize(10)
        .end()
        .to("http://unstable-service:8080/api")
        .onFallback()
            .setBody(constant("服务暂时不可用，请稍后再试"))
    .end();
```

### 10. 分布式追踪

```java
// 启用 OpenTelemetry 追踪
@Configuration
public class TracingConfiguration {
    
    @Bean
    public OpenTelemetryTracer openTelemetryTracer(Tracer tracer) {
        OpenTelemetryTracer otTracer = new OpenTelemetryTracer();
        otTracer.setTracer(tracer);
        otTracer.init(camelContext);
        return otTracer;
    }
}

// 在路由中使用
from("direct:traced")
    .to("http://service-a:8080")
    .to("http://service-b:8080")
    .to("direct:result");
```

---

## 总结

Apache Camel 是一个功能强大且灵活的集成框架，提供了：

1. **丰富的组件库**：支持 300+ 种协议和技术
2. **多种 DSL**：Java、XML、YAML 等多种定义方式
3. **企业集成模式**：开箱即用的 EIP 实现
4. **灵活的部署**：可在 Spring Boot、Quarkus、Standalone 等环境运行
5. **强大的生态系统**：与各种技术栈无缝集成

### 选择建议

- **Java DSL**：适合熟悉 Java 的开发者，提供类型安全和 IDE 支持
- **YAML DSL**：适合配置驱动的场景，更易于维护和版本控制
- **Spring Boot 集成**：推荐用于微服务架构
- **Quarkus 集成**：适合云原生和 GraalVM 场景

### 学习路径

1. 理解核心概念（Route、Endpoint、Exchange、Message）
2. 掌握基础路由定义
3. 学习常用 EIP（Choice、Filter、Splitter、Aggregator）
4. 实践数据转换和错误处理
5. 探索高级主题（自定义组件、性能优化、分布式追踪）

---

## 参考资源

- [Apache Camel 官方文档](https://camel.apache.org/manual/)
- [企业集成模式](https://www.enterpriseintegrationpatterns.com/)
- [Camel in Action 书籍](https://www.manning.com/books/camel-in-action-second-edition)
- [GitHub 示例](https://github.com/apache/camel-examples)

---

**文档版本**：1.0  
**最后更新**：2025-12-26  
**适用版本**：Apache Camel 4.x
