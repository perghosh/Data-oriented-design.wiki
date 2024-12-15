## Imperative vs declarative

Distinguishing between declarative and imperative development is crucial. Separating code into these distinct parts is essential for maintainable software.

Imperative developers focus on the 'how' of execution, optimizing for efficiency and hardware-level understanding. They provide the tools and infrastructure that enable declarative developers to focus on the 'what.'

Declarative developers prioritize a concise and high-level approach, minimizing the amount of code required. They leverage declarative paradigms to express intent rather than procedural steps.

Mixing declarative and imperative styles within the same codebase can often lead to complexity and confusion.

### Declarative and the domain
Declarative code typically manages domain-specific logic. This code is often hardcoded, meaning it's tailored to a specific use case. To write effective domain code, developers need a deep understanding of the domain itself. While this can be manageable for simple domains, it's less appealing for developers who often prefer coding over domain expertise.

Declarative logic might not be general-purpose code at all, that is often the goal. Browsers have HTML and CSS to display content, databases have SQL, programing editors might be configurable with XML or JSON.  
When developing software, it's crucial to consider future maintenance. C++ code, while powerful, can be notoriously difficult to modify. Each change often necessitates rebuilding and retesting the entire system. This makes it less ideal for integrating domain-specific logic directly into the language.
