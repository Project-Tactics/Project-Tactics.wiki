### C++
#### clang-format
- You can inspect the `.clang-format` file to know more about the formatting rules.
- The file is located under [./src/](https://github.com/Project-Tactics/Project-Tactics/blob/main/src/.clang-format) folder
- Enable the `format on save` and clang-format option on your IDE.
#### Spacing
- Use 4 spaces for indentation.
- Place the opening brace `{` on the same line as the function or control statement.
- Place the closing brace `}` on a new line.
#### Naming
- Use `camelCase` for variable names.
- Use `camelCase` for function names.
- Namespace names should be all `lowercase`.
- Use `PascalCase` for class and type names.
- use `_camelCase` for `private` member variables and functions (prefixed with `_`)
- When using acronyms in names, capitalize only the first letter ( `FSMState` -> `FsmState`, `ECSComponent` -> `EcsComponent` )
#### Classes
- Use only one section per access modifier. One `public:`, `private:` and `protected` accessor.
- Use default implementation for empty virtual destructor: `virtual ~Destructor() = default;`
- When overriding a virtual function just use the override keyword: `void method() override;`
#### Functions
- Force `[[nodiscard]]` attribute whenever possible.
- Do not use `const` by-value parameters.
#### Auto Keyword
- Use `auto` whenever is possible.
#### Namespace
- Use `using namespace` for relevant namespaces at the beginning of functions to avoid repetitive namespace qualifications.
#### Comments
- Use comments only to explain why we're doing something that might not be clear enough just by looking at the code.
- Use comments to give indication of something that could be improved. Provide a github issue link so we can properly keep track of it.
- Use comments to specify `TODO` in the form of `TODO(GithubUsername) MESSAGE`. If you can, provide a github issue link.
- Do not keep commented code around, just get rid of those lines.
#### Control Structures
- Place the else statement on the same line as the closing brace of the if block.
### CMake
Remember to treat CMake files as code; they should be reviewed and properly commented.
