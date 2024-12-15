## Imperative vs declarative

Distinguishing between declarative and imperative development is crucial. Separating code into these distinct parts is essential for maintainable software.

Imperative developers focus on the 'how' of execution, optimizing for efficiency and hardware-level understanding. They provide the tools and infrastructure that enable declarative developers to focus on the 'what.'

Declarative developers prioritize a concise and high-level approach, minimizing the amount of code required. They leverage declarative paradigms to express intent rather than procedural steps.

Mixing declarative and imperative styles within the same codebase can often lead to complexity and confusion.

### Declarative and the domain
Declarative code typically manages domain-specific logic. This code is often hardcoded, meaning it's tailored to a specific use case. To write effective domain code, developers need a deep understanding of the domain itself. While this can be manageable for simple domains, it's less appealing for developers who often prefer coding over domain expertise.

Declarative logic might not be general-purpose code at all, that is often the goal. Browsers have HTML and CSS to display content, databases have SQL, programing editors might be configurable with XML or JSON. Scripting is another approach, like Lua and Python, are frequently used to implement game logic and scientific computations, respectively. These languages offer a flexible and efficient way to automate tasks and create dynamic applications.    

When developing software, it's crucial to consider future maintenance. C++ code, while powerful, can be notoriously difficult to modify. Each change often necessitates rebuilding and retesting the entire system. This makes it less ideal for integrating domain-specific logic directly into the language.

### Imperative and domain logic should be kept separate
Imperative programming, which focuses on how to solve a problem, is the opposite of declarative programming, which focuses on what needs to be achieved. When using imperative code that serves a domain-specific context, it's crucial to maintain a clear separation between the two not mixing domain-specific into the imperative part.
Imperative programming, which focuses on how to solve a problem, is largely the opposite of declarative programming, which focuses on what needs to be achieved.  
A seemingly minor modification to imperative code, such as adding domain-specific logic, can unintentionally compromise its reusability. This can lead to significant consequences, potentially limiting the reuse of thousands of lines of code in other solutions.


### How to destroy code

General-purpose imperative code can easily be destroyed with domain-specific logic, leading to a significant risk of project failure. This common pitfall is often overlooked, but it can be identified early on by recognizing the signs of such entanglement. By proactively addressing this issue, you can prevent future problems and ensure project success. 

The primary challenge with mixing code types is that without understanding the importance of separation, the problem often goes unnoticed. Even when the issue becomes apparent, identifying the root cause can be difficult, leading to a series of smaller problems without a clear solution.

#### It's not rocket science, you know...
It shouldn’t be that difficult to understand though, some domains have incredibly steep learning curves. It takes years of focused study just to gain a basic understanding. How feasible is it for a developer to acquire the necessary knowledge to create practical software solutions in such complex areas? Other domains, while perhaps less complex, may necessitate separation due to factors like frequent changes, evolving regulations, or intricate dependencies. For instance, the sheer volume of interconnected threads in certain systems can make it nearly impossible for developers to fully grasp their relationships.  
Or building applications for a wide audience demands a flexible approach. You must anticipate a variety of user needs and design the software to accommodate them. A one-size-fits-all solution is often not feasible, but maintaining multiple codebases for each customer is unsustainable.  

#### Why is it so difficult to successfully land software projects?

It's a given that developers know how to code, as their primary role is to create software solutions. However, they are not domain experts. Software projects, especially large-scale ones, often involve complex systems that are challenging to understand, even for experienced developers.  
The skills required for successful software development vary widely, from language proficiency to architectural design.
Simply learning a programming language is not sufficient for building large-scale software. Years of experience and a deep understanding of software architecture are essential.  
For example: Microsoft Office has 350 millions lines of code, do you think they can ask chatgpt about best practices?  
I would say that the biggest reason for failure is that not knowing your limitations and trusting the wrong source. Very few developers have been in situations where they needed to manage more than +100.000 lines of code.  
  
It should be obvious that developers know how to code, they code solutions for use in different domains. They are developers, not domain specialists.  
Software projects are often large projects, it's much much harder to understand software from other developers compared to understand your own. And the skills for software developer vary a lot. Also it takes time to reach different levels in software development. Learning a language isn't that difficult, almost anyone with interest can learn a language in a year and produce something that works. Do this means that you know how to create large scale software?
I would say that the biggest reason for failure is that not knowing your limitations and trusting the wrong source.
For example: Microsoft Office has 350 millions lines of code, do you think they can ask chatgpt about best practices? Scaling software projects is not something you can search for and even if you try you might not like the answers you get. And most developers don't know how to do it. Very few developers have been in situations where they needed to manage only more than + 100.000 lines of code.  
A balanced approach to software development, combining both declarative and imperative programming, is essential for long-term success. Overreliance on declarative tools, especially in teams with limited imperative programming experience, can lead to significant challenges.  

