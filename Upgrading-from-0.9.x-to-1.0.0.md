### New View DSL

In `0.9.x` relation views were defined using a simple header (which was an array with symbols), but in 1.0.0 views are based on schemas:

``` ruby
class Users < ROM::Relation[:sql]
  schema(infer: true)

  # rom-sql 0.9.x
  view(:listing) do
    header { [:id, :name] }
    relation { order(:name) }
  end

  # rom-sql 1.0.0
  view(:listing) do
    schema { project(:id, :name) }
    relation { order(:name) }
  end

  # a list of attribute names as the second parameter works the same as in 0.9.x
  # this is the equivalent of the above:
  view(:listing, %i[id name]) do
    order(:name)
  end
end
```

In views `schema` block is executed in the context of the canonical relation schema, which means that you can use Schema API to specify a view schema in a concise way. Columns will be selected for you automatically.

### All relations have schemas

Relation schemas are now inferred by default **even when you don't specify it in a relation class**. This means that all commands use schemas for processing input, it *may* happen that some of your tests will start to fail if you somehow relied on *the lack of command input processing*.

If you still use custom input processors, they will be called prior calling schema-based processors, ie:

``` ruby
class CreatePost < ROM::Commands::Create[:sql]
  relation :posts
  register_as :create
  
  # Under the hood this will happen: `Posts#schema_hash.call(CreatePost#input.call(tuple))`
  input -> tuple { tuple.merge(uuid: SecureRandom.uuid) }
end
```

In many cases defining custom schema types will do the trick, so there shouldn't be any need for custom command input processors. In example the same thing can be achieved with a schema:

``` ruby
class Posts < ROM::Relation[:sql]
  schema(infer: true) do
    attribute :uuid, Types::PG::UUID.default(&SecureRandom.method(:uuid))
  end
end
```