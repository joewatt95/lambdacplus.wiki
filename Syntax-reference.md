# Grammar

```
main := stmt+
stmt := def_stmt | axiom_stmt | check_stmt | eval_stmt | theorem_stmt

def_stmt := 'def' var_name '=' expr | def var_name ':' expr '=' expr
axiom_stmt := 'axiom' var_name ':' expr
check_stmt := 'check' expr
eval_stmt := 'eval' expr
theorem_stmt := 'theorem' var_name expr ':' expr


expr := raw_expr | '(' expr ')' | fun_expr | pi_expr | proof_term
raw_expr := expr expr | let_expr | sigma_expr | pair_expr | type | fst | snd | var_name | ascription | expr arrow expr | inl | inr | match_expr | sum_expr | exists_pair_expr

fun_expr := fun arg+ '=>' expr
pi_expr := pi arg_annotated+ ',' expr
proof_term :=
    'assume' arg+ ',' expr |
    'have' var_name ':' expr ',' 'from' expr ',' |
    'have' expr ',' 'from' expr ',' expr |
    'show' expr ',' 'from' expr
let_expr :=
    let var_name ':=' expr in expr |
    let var_name ':' expr ':=' expr in expr |
    let '{' var_name ',' var_name '}' ':=' expr in expr
sigma_expr := sigma '('? var_name ':' expr ')'? ',' expr
pair_expr := '(' expr ',' expr ')'
sum_expr := expr '+' expr
match_expr := match expr 'with' '|' inl var_name '=>' expr '|' var_name '=>' expr 'End'
exists_pair_expr := '{' expr ',' expr '}'

arg := var_name | arg_annotated
arg_annotated := '(' var_name ':' expr ')'
ascription := '(' expr ':' expr ')'
type := 'Type' | 'Kind'
arrow := '->'
fun := 'fun' | 'λ' 
pi := 'Pi' 
let := 'let'
in := 'in'
sigma := 'Sigma' | 'Exists'
fst := 'fst'
snd := 'snd'
inl := 'inl'
inr := 'inr'
match := 'match'

var_name := <string>
```

# Overview and features

## Top level statements

## Expressions
