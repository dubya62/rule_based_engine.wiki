# The theory behind the rule based engine and database

## Example database file:
```
".*$0 if \(|\{? .*$1 \)! \{ .*$2 \} .*$3"~2:3:4 = "%0 %2 %3"~1:3:2;
".*$0 printf .*$1"~5 = "%0 puts %1"~2;
```

## Vocabulary
* **CLAUSE** - A single representation of some list of tokens. Uses special syntax rules and is delimited by quotes. Has optional metrics at the end.
* **TOKEN** - A single "word" inside of a clause. Tokens are separated by spaces.
* **METRICS** - Numbers (or _) attached to the end of a CLAUSE. Allows the engine to optimize tokens in different ways. There may be multiple METRICS per CLAUSE. METRICS are delimited by colons.
* **RULE** - A single line in the file, made up of a collection of CLAUSES joined by = and has an optional condition at the end.

## Vocabulary Examples
```
RULE = ".*$0 if \(|\{? .*$1 \)! \{ .*$2 \} .*$3"~2:3:4 = "%0 %2 %3"~1:3:2;
CLAUSE = ".*$0 if \(|\{? .*$1 \)! \{ .*$2 \} .*$3"~2:3:4
CLAUSE = "%0 %2 %3"~1:3:2
TOKEN = %0
TOKEN = %2
TOKEN = %3
METRICS = ~2:3:4
METRICS = ~1:3:2
```

## Optimization
* The rule based engine will use this database file to optimize a given list of strings (TOKENS) - we will refer to this as the INPUT TOKENS
* The database file's main purpose is to provide multiple representations for the same idea as well as a METRIC for each representation
* Each line represents a RULE.
* During optimization, the rule based engine will either minimize or maximize a certain METRIC for the INPUT TOKENS.
* To do this, the engine will execute each RULE consecutively. Rule 1 (on line 1), then Rule 2 (on line 2), ...
* To execute a rule, the engine will look at each CLAUSE of the RULE consecutively. It will then use the syntax rules to try to match the CLAUSE to a portion of the INPUT TOKENS.
* If no portion of the INPUT TOKENS matches any of the CLAUSES for a RULE, nothing happens. Simply move to the next RULE.
* Otherwise, we know that the matched portion of the INPUT TOKENS satisfies that RULE. We are now able to substitute any CLAUSE for this RULE in place of the matched INPUT TOKENS.
* When this match happens, the engine will find the CLAUSE that has either the highest (if maximizing) or lowest (if minimizing) value of the desired metric. Then move to the next RULE.
* If a substitution happened during a pass through the database, rerun the database.
* After applying every RULE in the file, the engine is done and we will theoretically have a list of TOKENS that is semantically equivalent, but much more efficient when measured with the desired METRIC.

## Drawbacks
* Matching against a large database requires a significant amount of computation (and scales with number of rules and number of clauses)
* Even if some tokens are semantically equivalent, there must be a specific CLAUSE for the match to happen
* Need to prevent circular rules

## Adding Knowledge to the Database
* To add knowledge, we can either add a RULE or add a CLAUSE to a rule
* To add a RULE, we create a function (list of TOKENS) and insert it into the file (with its metrics)
* To add a CLAUSE, we first prove that the CLAUSE is semantically equivalent to the RULE. We can then insert that CLAUSE along with its metrics (and =).
* Adding CLAUSES allows more representations of the same idea to be matched to a rule and optimized (increases the chance of this rule matching)
* Adding RULES allows more different ideas to be optimized (increases the number of rules to match with)
