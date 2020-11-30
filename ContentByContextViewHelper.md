# ContentByContextViewHelper

Returns rendered partial according to application context.

## Usage

The ViewHelper accepts the following parameters: 

* partial1 - the default partial for the default application context
* variables - an array of template variables
* partial2 - the partial if the provided context matches
* contexts - an array of application contexts

### Minimum

The ViewHelper only requires the path to the default partial1

`{xmvh:contentByContext(partial1: 'EXT:path/to/partial.html')}`

## Output



## Configuration