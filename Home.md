
<p align="center">
    <img src="https://th.bing.com/th/id/OIG.7v6fktCCvjGK96MYOI6Z?pid=ImgGn" width="300" height="300" style="display: block; margin: 0 auto" /> 

# Welcome to the Pint wiki! 
1. [What is pint?](#What-is-Pint?)
2. [Examples](#Examples)
3. [How to use](#Usage)
4. [Formal background of pint](#Formal-background-of-Pint) 
5. [Technologies](#technologies)


# What is Pint?
Pint is our self-made language, which uses emojis as keywords, and is meant to be simple and readable. 

It's a part of university project, but we cant't wait to see it evolve in future!
🍻 

# Examples
``` pint
💬 An infinite loop

🔁 {
    🖨️("🍺")
}
```
is transpiled into
``` python
# An infinite loop

while True:
    print("🍺")

```

# Usage
To transpile a Pint file to python, run `python debrewer.py <input> [-o <output>] [-t]`.

Without specifying flags the result will be saved in a file with the same name as the input file, but with the `.py` extension. The -o flag specifies the output file, and the -t flag specifies that the output file should be checked against typing consistency using [mypy](https://github.com/python/mypy).


# Formal background of Pint
### Tokens
[List of tokens](Tokens) in PLY format.

### Grammar
[Grammar](Grammar) is written in [EBNF](https://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_form).


# Technologies
Pint will be transpiled into Python script. Our parsing toolkit of choice is [PLY](https://github.com/dabeaz/ply).