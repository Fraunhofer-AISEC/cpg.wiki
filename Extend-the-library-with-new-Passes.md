# Create a new Pass

The user of the cpg library can implement its own passes by creating a subclass of `Pass` and implement the base function `accept(TranslationResult result)`. The remaining structure of the pass is free to be designed by the implementer.

# Register Pass
A newly create pass has to be registered with the Translation manager through its builder by calling `TranslationConfiguration.builder(). ... .registerPass(...)`.

# Modify Pass
A preexisting pass can be modified by extending it and overwriting its functions. For this purpose all members in library passes have the visibility `protected`. Depending on the modified pass internal constructs have to be respected. The `EvaluationOrderGraphPass` uses an internal handle structure. When extending this pass, it is necessary to add handlers of new Node types to the internal handler map. If a developer needs to override a pre-exisiting handler, the handle has to be implemented with the same signature to use the polymorphism feature. Additionally the mapping of `node type -> handler` needs to be replaced by a new entry `node type -> overridden` handler.