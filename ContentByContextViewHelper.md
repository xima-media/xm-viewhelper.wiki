# ContentByContextViewHelper

Returns rendered partial according to application context.

## Usage

The ViewHelper accepts the following parameters: 

* partial1 - the default partial for the default application context
* variables - an array of template variables
* partial2 - partial to be rendered if the provided context matches
* contexts - an array of application contexts

### Basic Example

The ViewHelper only requires the path to the default partial1

`{xmvh:contentByContext(partial1: 'EXT:path/to/partial.html')}`

### Full Example

`{xmvh:contentByContext(partial1: 'EXT:path/to/partial.html', variables: template1.variables, partial2: 'EXT:path/to/partial2.html', contexts: {1: 'Production/Standby'})}`

## Output

Rendered _partial1_ or _partial2_ is returned according to the current application context compared to the provided array of _contexts_.

## Configuration

_Partial2_ and the array of _contexts_ can be configured with TypoScript.

```
plugin.tx_xmviewhelper {
    settings {
        contentByContext {
            partial2 = EXT:xm_viewhelper/Resources/Private/Partials/ContentByContext/Partial2.html
            contexts {
            }
        }
    }
}
```