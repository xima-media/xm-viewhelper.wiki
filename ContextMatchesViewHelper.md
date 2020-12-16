# ContextMatchesViewHelper

Returns true if the given context matches the current Application Context.

## Arguments

### contexts

An array of contexts like Production or Production/Standby.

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

`{xmvh:contextMatches(contexts: {0: 'Production'})}`

## Output

The ViewHelper generates no output itself but can be used to trigger a certain output.

```
<f:if condition="{xmvh:contextMatches(contexts: {0: 'Production'})}">
    <f:then>
        YES
    </f:then>
    <f:else>
        NO
    </f:else>
</f:if>
```
