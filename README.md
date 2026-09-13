# Spring AI Demo (`pokemonSB`)

Building a simple Spring AI application requires minimal setup by leveraging Spring Boot's auto-configuration and the `ChatClient` API.

---

## Getting Started

### 1. Add Spring AI Dependencies

> **Prerequisite:** Using Spring Boot 3.2+

Add the Spring AI BOM and the OpenAI starter to your `pom.xml`. This abstracts away the underlying HTTP client calls and JSON parsing.

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.ai</groupId>
            <artifactId>spring-ai-bom</artifactId>
            <version>1.0.0-M1</version> <!-- Check for latest milestone -->
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.ai</groupId>
        <artifactId>spring-ai-openai-spring-boot-starter</artifactId>
    </dependency>
</dependencies>
```

---

### 2. Configure the API Key

**`application.properties`**

Spring AI will automatically configure the OpenAI connection if it finds the key in your environment.

```properties
spring.application.name=spring-ai-demo
spring.ai.openai.api-key=${OPENAI_API_KEY}
```

> [!TIP]
> Set `OPENAI_API_KEY` as an environment variable in your run configuration (e.g., in IntelliJ IDEA or your terminal) to avoid committing it to version control.

---

### 3. Create the Chat Controller

**Exposing the REST endpoint**

Spring AI provides `ChatClient.Builder` for a fluent, chainable API. We inject this builder directly into the controller to create our client instance.

```java
package com.example.springaidemo;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class ChatController {

    private final ChatClient chatClient;

    // Spring injects the autoconfigured builder
    public ChatController(ChatClient.Builder builder) {
        this.chatClient = builder.build();
    }

    @GetMapping("/api/chat")
    public String chat(@RequestParam(defaultValue = "Tell me a programming joke") String message) {
        return chatClient.prompt(message)
                         .call()
                         .content();
    }
}
```

---

### 4. Run and Test

**Send a GET request**

Start your application and test the endpoint through your browser, Postman, or terminal:

```bash
curl "http://localhost:8080/api/chat?message=Explain+dependency+injection+in+one+sentence"
```

---

## Next Steps: Adding Chat Memory

To allow the AI to remember previous messages in multi-turn conversations:

1. **Configure a `ChatMemory` Bean:**
   ```java
   import org.springframework.ai.chat.memory.ChatMemory;
   import org.springframework.ai.chat.memory.InMemoryChatMemory;
   import org.springframework.context.annotation.Bean;
   import org.springframework.context.annotation.Configuration;

   @Configuration
   public class AppConfig {
       @Bean
       public ChatMemory chatMemory() {
           return new InMemoryChatMemory();
       }
   }
   ```

2. **Register the Memory Advisor in `ChatController`:**
   ```java
   import org.springframework.ai.chat.client.advisor.MessageChatMemoryAdvisor;

   public ChatController(ChatClient.Builder builder, ChatMemory chatMemory) {
       this.chatClient = builder
               .defaultAdvisors(new MessageChatMemoryAdvisor(chatMemory))
               .build();
   }
   ```

3. **Pass Conversation ID in Chat Requests:**
   ```java
   import static org.springframework.ai.chat.client.advisor.AbstractChatMemoryAdvisor.CHAT_MEMORY_CONVERSATION_ID_KEY;

   @GetMapping("/api/chat")
   public String chat(
           @RequestParam(defaultValue = "Tell me a programming joke") String message,
           @RequestParam(defaultValue = "default") String conversationId) {
       return chatClient.prompt(message)
                        .advisors(a -> a.param(CHAT_MEMORY_CONVERSATION_ID_KEY, conversationId))
                        .call()
                        .content();
   }
   ```
