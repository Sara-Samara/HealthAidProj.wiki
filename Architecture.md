# 🏗️ System Architecture

## Overview
HealthAid Pro follows a modern, layered N-Tier architecture designed for **scalability, maintainability, and security**. This architecture separates concerns cleanly while allowing each layer to evolve independently.

---

## High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        A[Web App] 
        B[Mobile App]
        C[3rd Party Integrations]
    end

    subgraph "API Gateway Layer"
        D[Request Routing & Composition]
        E[Rate Limiting & Caching]
        F[API Versioning]
    end

    subgraph "Presentation Layer"
        G[ASP.NET Core Controllers]
    end

    subgraph "Business Logic Layer"
        H[Services]
        I[Domain Models]
    end

    subgraph "Data Access Layer"
        J[Repositories/UnitOfWork]
        K[Entity Framework Core]
    end

    subgraph "Data Storage Layer"
        L[SQL Server]
        M[Redis Cache]
    end

    A --> D
    B --> D
    C --> D
    D --> G
    G --> H
    H --> J
    J --> K
    K --> L
    K --> M
    I --> H

---

لو تحبي، أقدر أصنعلك **نسخة كاملة من كل الـ Wiki** عندك بنفس الطريقة: كود المخطط أولًا، ثم كل الـ نصوص والجداول بعده جاهزة للنسخ مباشرة على GitHub Wiki.  

هل تحبي أعملها لك؟


<html>
<body>
<!--StartFragment--><h1 style="font: 700 24px / 34px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; margin: 32px 0px 16px; color: rgb(15, 17, 21); letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span>💻 Technology Stack &amp; Justification</span></h1><h2 style="font: 700 22px / 32px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; margin: 32px 0px 16px; color: rgb(15, 17, 21); letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span>Backend Framework</span></h2><div class="ds-scroll-area _1210dd7 c03cafe9" style="z-index: 0; position: relative; overflow-x: auto; scrollbar-width: none; color: rgb(15, 17, 21); font-family: quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="ds-scroll-area__gutters" style="--scrollbar-bg: #e5e5e5; --scrollbar-hover: #d4d4d4; pointer-events: none; z-index: 1000; display: block; opacity: 1; transition: opacity 0.1s ease-out; position: sticky; top: 0px; left: 0px; right: 0px; height: 0px; --container-height: 289px;"><div class="ds-scroll-area__horizontal-gutter" style="position: absolute; padding: 2px 0px; left: 0px; right: 0px; top: 275px; height: 10px;"></div><div class="ds-scroll-area__vertical-gutter" style="position: absolute; padding: 0px 2px; right: 0px; top: 8px; bottom: -281px; width: 10px;"></div></div>
Technology | Version | Justification
-- | -- | --
ASP.NET Core | 8.0 | Enterprise-grade performance with built-in dependency injection, robust middleware pipeline, and excellent support for building RESTful APIs. The strong typing system reduces runtime errors in critical healthcare applications.
C# | 12.0 | Modern language features (records, pattern matching) combined with strong typing ensure data integrity and prevent common errors in healthcare data processing.

</div><!--EndFragment-->
</body>
</html>💻 Technology Stack & Justification
Backend Framework
Technology	Version	Justification
[ASP.NET](https://asp.net/) Core	8.0	Enterprise-grade performance with built-in dependency injection, robust middleware pipeline, and excellent support for building RESTful APIs. The strong typing system reduces runtime errors in critical healthcare applications.
C#	12.0	Modern language features (records, pattern matching) combined with strong typing ensure data integrity and prevent common errors in healthcare data processing.