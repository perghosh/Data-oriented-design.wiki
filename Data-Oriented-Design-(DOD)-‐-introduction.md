DOD or data oriented design development, what is it and how to do it

## Data Oriented Design - Pros and cons
**Pros**
- **Performance:** Faster execution times, reduced memory consumption
- **Efficiency:** Faster development, reusable code
- **Simplicity:** Less code to manage, easier bug identification.
- **Stability:** Fewer bugs, improved system reliability
- **Developer:** Reduced stress, decreased cognitive load

**Cons**
- Initial development time may be longer as developers adapt to a new paradigm.
- Requires a deeper understanding of computer architecture and low-level programming concepts.
- Very different from how humans think.

### Data Oriented Design in one sentence = "Format data to maximize CPU efficiency"

# Data Oriented Design - why do it

**Ultimately, computers only understand machine code and binary data. This is the foundation of data-oriented design.**

Data Oriented Design = build logic around patterns, patterns that works well for the CPU.  
  
A computer's central processing unit (CPU) can only execute machine code, a binary language of 0s and 1s. Programming languages like C++, C# or Java, must be converted into this machine code before the computer can understand and process it. Tools like compilers and interpreters, are used to convert programming code to machine code, the computer's native language.  
While computers may seem limited, understanding only a few simple instructions represented by 0s and 1s, their speed and precision are extreme. This makes them usefull in a wide range of tasks.  
  
The challenge for developers is translating complicated human information into a computer-processable format, ensuring that the computer's output is usefull, accurate and user-friendly. This is not as easy as you might think.  
  
The amount of code needed to achieve this can vary significantly and may sometimes be massive. Beyond just being massive, the code must also be correct, manageable, and often easy to extend or modify to accommodate new functionality. Unfortunately, the world humans live in is constantly changing, making adaptability a crucial aspect of software design.  
You wouldn’t want to spend thousands of hours creating computer programs for a specific task, only to discover later that circumstances have changed.  


### Developer challenges
The challenging part of software development isn’t learning a programming language to write code—almost anyone can do that if they’re interested. The real difficulty lies in learning how to manage code effectively: ensuring the compiled machine code is error-free, maintainable, and adaptable for future modifications.

### Keep the house in order and clean - a metaphor
A blank slate of a home is a designer's dream. In the beginning, everything has its place, what to add and finding it is a breeze. Before you know it, a house can become overwhelmed with possessions. Maintaining order is key to easily finding what you need.  
A home needs order and flexibility to remain pleasant and functional. Mess up the home and even the nicest house is not as pleasant any more.  

Same with code. A new codebase is a dream, easy to add stuff and easy to understand. Surprisingly quickly, you may find yourself spending time in locating specific code segments or understanding their intended behavior.
  
### Keep the code in order and clean
Just as homes have designated spaces for specific functions—kitchens for cooking, bedrooms for sleeping, and bathrooms for personal hygiene—computers have core functionalities and operating systems that govern their behavior. Developers must understand these areas to maintain clean and organized code.  
What software often do is to collect information from users, store it in internal memory, process it as needed, provide feedback to the user, and potentially save it for future use.  
A significant portion of a developer's work involves writing code for reading and writing data to various locations, often converting it into formats that are easily understood and utilized by users.

### Code explodes in size
When data is close to users, it should also be presented in a format and structure that they can easily understand. Human-readable data formats are fundamentally different from what works well for computers to process.  
On the positive side this code is simple to read because you can describe it in terms that is easy to understand but a lot more code is needed when data is in Human-readable data format.  
Code that directly interacts with users, often referred to as the User Interface (UI), typically consists of, or should strive for, declarative programming paradigms (declarative programming contrasting sharply with imperative programming).  
  
Early transformation when data leaves user or late when it reaches user into or away from a machine-friendly format is crucial for streamlining code and improving efficiency. 
This suggests that when a web browser acts as the user interface, the separation of concerns between domain logic and data structures optimized for computer processing can be effectively implemented within the browser environment.

**In scenarios where domain logic is defined within the code...**  
Keeping human-readable data formats for inter-system communication will necessitate extensive conversion logic, leading to increased code size, potential performance bottlenecks and code that are difficult to adapt to changes.  
Experienced developers can often spot the maintainability of a codebase by simply reading portions of it and evaluating how deeply the domain logic is intertwined with the underlying technology. This evaluation provides a strong indication of the challenges that may arise when working with the code. Domain logic going deep is not good. Try to avoid it

## Let's get practical. How about using "string"?
C++ string objects, such as `std::string`, are designed to efficiently manage text within code.
The `std::string` class exemplifies data-oriented design, offering a clear interface for string manipulation. It leverages a well-known data pattern that most C++ developers are familiar with.
A sequence of bytes terminated by a zero byte. `std::string` and many other string implementations are based on this zero-terminated byte sequence pattern.  
This pattern is CPU-friendly, cache-efficient, and easy to manipulate. Its extensive usage demonstrates the ease of reusing data-oriented code in various contexts. 
And it's easy to see why separating domain logic from data pattern logic is crucial. Injecting domain logic into data-oriented code designed for specific patterns immediately destroys it.

There are numerous implementations for common data patterns like JSON and XML, making it easy to find shared code solutions. Developing custom implementations for internal data patterns used within applications is often easier than you might think.
By investing time upfront to create well-structured, reusable code, you can preserve its value even if the domain changes. While this requires more initial thought and effort, the long-term gains are significant.

Programming languages like C++, JavaScript, C#, Python, HTML, CSS, SQL, and others exemplify common data patterns for developers.
While a pattern can take many forms, its effectiveness for internal application logic hinges on how easily a computer can process it and how hard it is to implement for developers. This makes it relatively straightforward to determine whether a pattern is well-suited for a given task

 A pattern can be almost anything but based on how easy it is for the computer to work with its not that difficult to figure out if the pattern is good to use solving internal applicatoin logic.