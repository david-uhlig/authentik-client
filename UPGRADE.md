# Authentik Client Upgrade Guide

Follow this guide to upgrade Authentik Client to the next version

## Version 0.2.x

This version introduces breaking changes that may require your attention.

### Removed `Authentik::ApiProxy`

The `Authentik::ApiProxy` class has been removed. The preferred way of calling endpoints is now directly on the `Authentik::Client` instance. Calling endpoints through an API group still works, but only with the full endpoint name:

```ruby
client = Authentik::Client.new
# >= 0.2.0
client.core_users_list # preferred
client.core.core_users_list # still works
# previously supported (< 0.2.0)
client.core.users_list # not supported in >= 0.2.0
client.core.core_users_list
```

### API group return type

Calling an API group on an `Authentik::Client` instance now returns an `Authentik::Api::<Group>Api` instance instead of an `Authentik::ApiProxy` instance.

```ruby
client = Authentik::Client.new
# >= 0.2.0
client.core # => #<Authentik::Api::CoreApi ...>
# previously (< 0.2.0)
client.core # => #<Authentik::ApiProxy ...>
```
