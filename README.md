# Pokémon Pixel Guesser (`pokemonSB`)

> An interactive full-stack web application where users draw Pokémon using a drag-and-drop / paint pixel grid in **Next.js**, and a **Spring AI multimodal backend** identifies the Pokémon to return official artwork and details from a **PostgreSQL** database.

---

## 💡 Project Idea & Overview

The goal of **pokemonSB** is to combine nostalgic pixel art creation with modern multimodal generative AI:

1. **Pixel Art Canvas (Frontend)**: Users create Pokémon artwork on an interactive, fluid pixel grid with drag-and-drop / continuous drag-painting color palettes.
2. **AI Vision Recognition (Spring AI)**: The canvas image is converted to Base64 and sent to a Spring Boot backend powered by Spring AI. The multimodal vision model evaluates the pixel drawing and identifies the Pokémon name.
3. **Database Asset Lookup (PostgreSQL)**: The backend queries a PostgreSQL database containing official Pokémon metadata (names, official high-res artwork URLs, types, stats).
4. **Instant Reveal**: The frontend displays the official Pokémon card, comparing the user's pixel art with the official artwork.

---

## 🏗️ Architecture & Deployment

This architecture pairs a **Next.js drawing interface** with a **multimodal Spring AI backend**, using a **PostgreSQL database** as the final source of truth for official assets.

```mermaid
flowchart LR
    subgraph Frontend["Frontend (Vercel)"]
        UI["Next.js (React) UI"]
        Canvas["Pixel Art Canvas (Drag & Paint)"]
        Export["Export Base64 Image"]
    end

    subgraph Backend["Backend (Render)"]
        API["Spring Boot REST Controller"]
        SpringAI["Spring AI ChatClient (Multimodal)"]
    end

    subgraph CloudServices["External & Data Layer"]
        OpenAI["OpenAI Vision Model (GPT-4o)"]
        Postgres[("PostgreSQL Database")]
    end

    Canvas --> Export
    Export -->|"POST /api/pokemon/identify"| API
    API --> SpringAI
    SpringAI <-->|"Vision Prompt + Image Media"| OpenAI
    SpringAI -->|"Guessed Name"| API
    API -->|"findByNameIgnoreCase(name)"| Postgres
    Postgres -->|"Pokemon Entity (Photo URL)"| API
    API -->|"Response: { name, photoUrl }"| UI
```

### Hosting Strategy:
- **Frontend**: Deployed on **Vercel** for fast edge routing and optimal Next.js SSR/CSR performance.
- **Backend**: Containerized Spring Boot service hosted on **Render**.
- **Database**: Managed **PostgreSQL** instance on Render / Supabase / Neon.

---

## 🧠 Spring AI Multimodal Backend

### 1. Dependencies (`pom.xml`)

Using Spring Boot 3.2+:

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
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <scope>runtime</scope>
    </dependency>
    <dependency>
        <groupId>org.springframework.ai</groupId>
        <artifactId>spring-ai-openai-spring-boot-starter</artifactId>
    </dependency>
</dependencies>
```

### 2. Configuration (`application.properties`)

```properties
spring.application.name=pokemon-sb-service

# OpenAI API Key (configured via environment variable)
spring.ai.openai.api-key=${OPENAI_API_KEY}
spring.ai.openai.chat.options.model=gpt-4o

# PostgreSQL Database Configuration
spring.datasource.url=${DATABASE_URL:jdbc:postgresql://localhost:5432/pokemondb}
spring.datasource.username=${DATABASE_USER:postgres}
spring.datasource.password=${DATABASE_PASSWORD:postgres}
spring.jpa.hibernate.ddl-auto=update
```

> [!TIP]
> Keep `OPENAI_API_KEY` and database credentials in your environment variables or secret manager—never commit secrets to version control.

### 3. Multimodal Identification Controller

The controller decodes the Base64 image payload from the Next.js frontend, feeds it to Spring AI as image `Media`, queries PostgreSQL for the official record, and returns the response.

```java
package com.example.pokemonsb.controller;

import com.example.pokemonsb.dto.GuessedPokemonResponse;
import com.example.pokemonsb.dto.PixelArtPayload;
import com.example.pokemonsb.entity.Pokemon;
import com.example.pokemonsb.repository.PokemonRepository;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.messages.UserMessage;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.ai.model.Media;
import org.springframework.util.MimeTypeUtils;
import org.springframework.web.bind.annotation.*;

import java.util.Base64;
import java.util.List;

@RestController
@RequestMapping("/api/pokemon")
@CrossOrigin(origins = "*") // Configure with your Vercel domain in production
public class PokemonIdentifierController {

    private final ChatClient chatClient;
    private final PokemonRepository pokemonRepository;

    public PokemonIdentifierController(ChatClient.Builder builder, PokemonRepository pokemonRepository) {
        this.chatClient = builder.build();
        this.pokemonRepository = pokemonRepository;
    }

    @PostMapping("/identify")
    public GuessedPokemonResponse identifyPokemon(@RequestBody PixelArtPayload payload) {
        // 1. Decode base64 image from Next.js frontend
        byte[] imageBytes = Base64.getDecoder().decode(payload.getBase64());
        var media = new Media(MimeTypeUtils.IMAGE_PNG, imageBytes);

        // 2. Multimodal prompt to Spring AI
        var userMessage = new UserMessage(
            "Identify the Pokemon in this pixel art. Return strictly the name, nothing else.", 
            List.of(media)
        );

        String guessedName = chatClient.prompt(new Prompt(userMessage))
                                       .call()
                                       .content()
                                       .trim();

        // 3. PostgreSQL Database lookup for official asset
        Pokemon entity = pokemonRepository.findByNameIgnoreCase(guessedName);
        if (entity == null) {
            return new GuessedPokemonResponse(guessedName, null, "Pokemon not found in official database");
        }

        return new GuessedPokemonResponse(entity.getName(), entity.getPhotoUrl(), "Success");
    }
}
```

### 4. Database Entity & Repository

```java
package com.example.pokemonsb.entity;

import jakarta.persistence.*;

@Entity
@Table(name = "pokemon")
public class Pokemon {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String name;

    @Column(name = "photo_url", nullable = false)
    private String photoUrl;

    // Getters and Setters
    public Long getId() { return id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getPhotoUrl() { return photoUrl; }
    public void setPhotoUrl(String photoUrl) { this.photoUrl = photoUrl; }
}
```

```java
package com.example.pokemonsb.repository;

import com.example.pokemonsb.entity.Pokemon;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface PokemonRepository extends JpaRepository<Pokemon, Long> {
    Pokemon findByNameIgnoreCase(String name);
}
```

---

## ⚡ Next.js Grid Performance Optimization

Painting on a pixel grid (e.g. 32x32 = 1,024 cells, or 64x64 = 4,096 cells) can suffer from lag if implemented naively with React DOM state.

### Recommended Approaches for 60 FPS Painting:

1. **HTML5 Canvas vs. DOM Nodes**:
   - Instead of rendering thousands of `<div>` elements that trigger React re-renders on mouse drag, use an HTML5 `<canvas>`.
   - Drawing pixels directly using `canvasContext.fillRect()` runs on hardware-accelerated GPU pipelines without DOM overhead.

2. **Pointer Events & Pointer Capture**:
   - Use `onPointerDown`, `onPointerMove`, and `onPointerUp` with `element.setPointerCapture(event.pointerId)`.
   - Prevents lost drag inputs when the user draws quickly outside the canvas boundaries.

3. **`requestAnimationFrame` Throttling**:
   - Throttle continuous mouse move / paint events to screen refresh rates using `requestAnimationFrame`.

4. **1D Pixel Buffer for State**:
   - Store pixel states in a typed array (e.g. `Uint32Array` or `Uint8ClampedArray`) instead of a 2D JavaScript array for instant serialization and minimal memory footprint.

---

## 🚀 Execution & Testing

### Test Identification API with cURL

```bash
curl -X POST "http://localhost:8080/api/pokemon/identify" \
     -H "Content-Type: application/json" \
     -d '{"base64": "<BASE64_ENCODED_PNG_STRING>"}'
```

---

## 🗺️ Project Implementation Roadmap

- [x] Spring AI Multimodal setup & OpenAI configuration
- [x] PostgreSQL schema for Pokémon assets and names
- [ ] Next.js project initialization with pixel canvas & color picker palette
- [ ] Vercel deployment pipeline setup for Next.js frontend
- [ ] Dockerize Spring Boot backend and deploy to Render
- [ ] Seed PostgreSQL with Generation 1–9 Pokémon artwork URLs
- [ ] Add real-time confidence scores and chat memory for guessing revisions
