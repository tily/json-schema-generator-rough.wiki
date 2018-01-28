Welcome to the json-schema-generator-rough wiki!

## Memo (20180101)

```ruby
=begin
{
  type: object
  properties: {
    path: {
      type: array,
      items: {
        type: object,
        properties: {
          type: object,
          naha: {
            type: object,
            patternProperties: {
              ".*": {
                 type: string
              }
            }
          }
        }
      }
    }
  }
}
=end

def main
  jsonpath = '$.path[*].hoge.naha.*'
  p jsonpath.scan(/(\.[^\[\]]+)(\[|\.)?/)
end

def rec(arr, params)
  recursive(pop)
end

main
```