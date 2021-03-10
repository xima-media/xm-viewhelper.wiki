# ArrayFromDelimiterStringViewHelper


## Arguments

### string

The string to be parsed.

#### Type

string

#### Required

True

### delimiter

The delimiter to separate the values.

#### Type

string

#### Required

True

### ignore

An indicator to ignore values.

#### Type

string

#### Required

False

## Usage

### Basic

`{xmvh:structure.arrayFromDelimiterString(string: someString, delimiter: ':')}`

### Full

`{xmvh:structure.arrayFromDelimiterString(string: someString, delimiter: ':', ignore: '*')}`

## Output

An array containing the parsed values;
