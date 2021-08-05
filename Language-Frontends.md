# What is a language frontend?

## What is expected to be handled in a language frontend?

* Beginning with https://github.com/Fraunhofer-AISEC/cpg/pull/504, if a language frontend creates a `NewExpression`, it must also set an initialiser, even if it is just an implicit `ConstructExpression`.

## What SHOULD not be done in a language frontend?