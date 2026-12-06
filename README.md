# PLAIN Programming Language Extension for Zed

For more information about PLAIN, see https://github.com/mwhickson/plain.

To regenerate its Tree-sitter parser without Node.js, run `tree-sitter generate --js-runtime native` from `tree-sitter-plain`.

Ensure `[grammars.plain]` points to the right Git revision in `extension.toml`:

e.g. `rev = "..."`
