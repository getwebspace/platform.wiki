##### Table of Contents  
[About controllers](#about)  
[About Twig](#twig)  
[First steps](#first-steps)  
[Additional features Twig](#functions-twig)  
[Models and Twig](#functions-twig)  
[Mixins](#mixins)  

<a name="about"><h2>About controllers</h2></a>
All controllers have their own name according to a given pattern: `[layer]:[entity]{:[subentity]}:[action]`, where:
1. `layer` - at the moment there are three of them: `common`, `cup` and `api`;
2. `entity` - model name;
3. `subentity` - sub model name;
4. `action` - produced action (most often `list`, `add`, `edit`, `delete` repeating `CRUD`).

Example:
`api:entity`, `cup:user:list`, `cup:user:subscriber:add`, `common:user:register`, `common:catalog:list`

