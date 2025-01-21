Why Hungarian?  

The Benefits of Hungarian Notation are many.

Hungarian Notation, a system of prefixes, postfixes and other markers to describe code for developers, it offers several advantages:

- **Increased Development Speed:** By clearly defining variables, including their type or purpose, developers can more easily read and understand the code.
- **Reduced Errors:** It minimizes the risk of using variables incorrectly
- **Clarity:** The explicit prefixes enhance code meaning.
- **Enhanced Collaboration:** Hungarian Notation fosters better teamwork by establishing a consistent naming convention across the project.
- **Simplify Code Reviews:** It streamlines code reviews by making it easier for reviewers.
- **Reduced Cognitive Load:** By providing immediate visual cues about variable types.
- **Faster decision-making:** as developers spend less time deliberating over variable names.

[From Microsoft: Hungarian Notation](https://learn.microsoft.com/en-us/previous-versions/visualstudio/visual-studio-6.0/aa260976(v=vs.60))
*Quote*
> This monograph is intended to give you the flavor of the major ideas behind the conventions.  
> When confronted with the need for a new name in a program, a good programmer will generally consider the following factors to reach a decision:  
> 1. Mnemonic value—so that the programmer can remember the name.
> 2. Suggestive value—so that others can read the code.
> 3. "Consistency"—this is often viewed as an aesthetic idea, yet it also has to do with the information efficiency of the program text. Roughly speaking, we want similar names for similar quantities.
> 4. Speed of the decision—we cannot spend too much time pondering the name of a single quantity, nor is there time for typing and editing extremely long variable names.

Note: **Mnemonic value—so that the programmer can remember the name.**.  
Why write code for non-developers?  


## Styleguide used in this repo

**Types**

| Postfix | Description | Sample |
| ------------ | ----------- | ------ |
| `b`* | **boolean** | `bool bOk, bIsOk, bIsEof, bResult;` |
| `i`* | **signed integer** (all sizes) | `int iCount;` `int64_t iBigValue;` `int16_t iPosition; char iCharacter;` |
| `u`* | **unsigned integer** (all sizes) | `unsigned uCount;` `uint64_t uBigValue;` `uint8_t uCharacter;` `size_t uLength;` |
| `d`* | **decimal values** (double, float) | `double dSalary;` `float dXAxis;` `double dMaxValue;` |
| `p`* | **pointer** (all, including smart pointers) | `int* piNumber;` `int piNumber[20];` `void* pUnknown;` `std::unique_ptr<std::atomic<uint64_t>[]> pThreadResult;` |
| `e`* | **enum values** | `enum enumBodyType { eUnknown, eXml, eJson };`  `enumBodyType eType = eJson;` |
| `it`* | **iterator** | `for( auto it : vectorValue ) {...}` `for( auto it = std::begin( m_vectorOption ), itEnd = std::end( m_vectorOption ); it != itEnd; it++ ) {...}` |
| `m_`* | **member variables** | `uint64_t m_uRowCount;`  `std::vector<column> m_vectorColumn;` `uint8_t* m_puTableData = nullptr;` |
| `string`* | **all string objects** | `std::string_view stringName;`  `std::string stringName;` `std::wstring stringName;` |
| *`_` | **view declaration** | `boost::beast::http::file_body::value_type body_;` |

Objects get full name in lowercase (or first character for each name in uppercase if abbreviated)  
Sample:
```cpp
std::pair<std::string_view,std::string_view> pairSelect;
std::vector<std::pair<std::string, gd::variant>> vectorNameValue;
std::vector< detail::row > vectorBody;
pugi::xml_node xmlnodeQueries;
gd::sql::query queryInsert;
CDocument* m_pdocument;
CApplication* m_papplicationMain;
CThisIsAVeryLongClassNameToShowAbbriviation TIAVLCNTSA;
```
Note that in situations where type is so "strange" that is difficult to select proper name then end name with `_`. Ending with _ (underscore) means that you can name it to whatever you want.

**Scope**
| Prefix | Description | Sample |
| ------------ | ----------- | ------ |
| *`_g` | **global reach**, global methods and variables | `CApplication* papplication_g;` |
| *`_s` | **static**, like free functions and static variables within objects and methods with file scope | `static std::string m_stringCity_s;` |
| *`_d` | **debug names**, names that are used for debugging | `std::string stringCommand_d;` |

Sample:
```cpp
#ifndef NDEBUG
   std::string stringCommand_d;
   const char* pbszCommand_d = nullptr;
   stringCommand_d = name(); 
   pbszCommand_d = stringCommand_d.c_str();
#endif
```


**Code layers** 
| Type | Description |
| ------------ | ----------- |
| `general code` | Similar to stl, general code is written in lower case leters |
| `source code` | Source code can be used by any target. Each part in source is placed in some sort of namespace. Style is in PascalCase and each class starts with `C` |
| `target code` | Code in each separate target are only used in that target and isn't placed in a namespace, other than that style is similar to source code |
| `play code` | no rules, do as you wish |
| `test code` | no rules, do as you wish |

## About Hungarian Notation or evolution of it
*Why write code with this style*

- Improved Code Search and Navigation:
  -  Consistent naming conventions make it incredibly easy to search for specific variables across the entire codebase. This significantly speeds up debugging, refactoring, and understanding existing code.

- Enhanced Code Readability and Collaboration:
  -  When all developers adhere to the same naming conventions, the code becomes much easier to read and understand, even for developers who are unfamiliar with specific parts of the project. This fosters better collaboration and knowledge sharing within the team.

- Reduced Cognitive Load and Improved Flow:
  - When developers can quickly grasp what variables are.  it significantly reduces the mental effort required to understand code to work with it. Not needing to remember variables frees up cognitive resources. When variable names clearly indicate their type or purpose, developers can more easily identify the relevant parts of the code that require their attention, without being distracted by irrelevant details.
  
- Increased Development Speed:
  - With a well-defined set of naming conventions, developers can quickly select appropriate names for variables, reducing the time spent on trivial decisions. This can lead to a noticeable increase in development speed and overall productivity.

- Forced Reflection on Object Purpose:
  - If a variable containing the object name is difficult to understand, it often signals an issue with the object's name itself. Developers are forced to critically evaluate the object's purpose and consider if a more suitable name exists.


### Learn while reading code
Developers read a lot of code. To improve their skills, they should write code that's easy to learn from. 

This coding style uses abbreviations for primitive C++ types and common names for frequently used objects. Object names are prefixed with class name to make it clear what it is. Other than that, code is not abbreviated. This approach helps developers focus on domain objects and key variables, rather than getting bogged down with reading EVERYTHING.
It reduces cognitive load, as our short-term memory can typically hold about 5-8 names for about 20 seconds and impedes the cognitive resources necessary for process what code does. 
By minimizing cognitive overhead on temporary or irrelevant details, this coding style prioritizes skill in development and efficient comprehension.

If you write 100 lines of code, maybe 10 lines are important to understand what it does. If it is easy to find the important code, the rest can be skipped. Code is easier to read.
