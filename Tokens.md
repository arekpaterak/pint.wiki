```
t_TYPE = r"🔢|⏺️|🆒|🔠"
t_LEFTARROW = r"<"
t_RIGHTARROW = r">"

t_FLOAT = r"(\+|-)?\d+\.\d+"
t_INT = r"(\+|-)?\d+"
t_BOOLEAN = r"✅|❌"
t_STRING = r"\".*\"|✏️\“.*\”"
t_NONE = r"🌌"

t_IDENTIFIER = r"[a-zA-Z_][a-zA-Z0-9_]*"

t_CLASS = r"🏛️"
t_INHERITS = r"👨‍👦"
t_SELF = r"🤗"
t_CONSTRUCTOR = r"🏗️"

t_FUNCTION = r"🍺"
t_RETURNARROW = r"->"

t_LBRACE = r"\{"
t_RBRACE = r"\}"
t_LPAREN = r"\("
t_RPAREN = r"\)"
t_LBRACKET = r"\["
t_RBRACKET = r"\]"

t_COLON = r":"
t_COMMA = r","
t_DOT = r"\."

# assignment operators
t_ASSIGN = r"="
t_PLUSASSIGN = r"\+="
t_MINUSASSIGN = r"-="
t_TIMESASSIGN = r"\*="
t_DIVIDEASSIGN = r"/="
t_MODULOASSIGN = r"%="
t_POWERASSIGN = r"\^="
t_FLOORASSIGN = r"//="

# arithmetic operators
t_PLUS = r"\+"
t_MINUS = r"-"
t_TIMES = r"\*"
t_DIVIDE = r"/"
t_MODULO = r"%"
t_POWER = r"\^"
t_FLOOR = r"//"

# comparison operators
t_LESS = r"🐜"
t_LESSEQUAL = r"🐜⚖️"
t_GREATER = r"🐘"
t_GREATEREQUAL = r"🐘⚖️"
t_EQUAL = r"⚖️"

# logical operators
t_AND = r"and"
t_OR = r"or"
t_NOT = r"not"

# data structures
t_LIST = r"🐍"
t_TUPLE = r"🌼"
t_DICT = r"🗺️"
t_SET = r"🗑️"

# if and match
t_TREE = r"🌲"
t_LEAF = r"🍃"
t_FALLENLEAF = r"🍂"

# loops
t_LOOP = r"🔁"

# flow control
t_BREAK = r"🛑"
t_CONTINUE = r"🚦"
t_RETURN = r"🦞"
t_PASS = r"🦥"

# importing
t_IMPORT = r"🚢"
t_FROM = r"🏝️"
t_AS = r"🤿"

# aliases
t_PRINT = r"🖨️"

t_NEWLINE = r'\n'

# comments
t_MULTILINECOMMENT = r"💬⬇️(.|\n)*?💬⬆️\n"
t_ONELINECOMMENT = r"💬.*\n"
```