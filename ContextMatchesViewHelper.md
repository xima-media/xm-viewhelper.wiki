# ContextMatchesViewHelper

Returns true if the given context matches the current Application Context.

## Arguments

### contexts

An array of contexts like Production/Standby.

#### Type

Array

#### Required

False 

## Usage

### Basic

`{xmvh:contextMatches()}`

If the contexts are configured using Typoscript:

```
plugin.tx_xmviewhelper {
    settings {
        contextMatches {
            contexts {
              1 = YourContext
            }
        }
    }
}
```

### Full

`{xmvh:contextMatches(contexts: {0: 'Production/Standby'})}`

## Output

